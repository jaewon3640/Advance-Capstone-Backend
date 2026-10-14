# ADR 001 — AI 엔진 웹 프레임워크: Flask → FastAPI 전환

- 상태: 채택됨 (Accepted) — Phase 2에서 구현(2026-07-05)·EC2 배포(2026-07-11) 완료
- 작성일: 2026-08-05 (**백필** — 결정 시점 2026-06-30, Phase 0′-A에서 소급 기록)
- 관련: [architecture.md §2](../architecture.md) · [ADR 003](003-task-store-redis.md) · [ADR 004](004-callback-vs-message-broker.md) · [troubleshooting.md 사례 12](../troubleshooting.md)

## 맥락 (Context)

AI 엔진(`ai-engine`)은 기사 본문을 받아 **요약 → 편향 라벨링 → 팩트체크 → 편향 분석**을 수행하고 결과를 백엔드로 콜백하는 서비스다. 2026-06-30 코드 진단에서 확인된 상태:

- **`app.run()` 개발 서버로 운영 중.** Werkzeug 개발 서버는 프로덕션 사용을 스스로 경고하는 단일 프로세스 구성.
- **요청마다 raw `threading.Thread`를 무제한 생성**해 파이프라인을 실행. 상한이 없으므로 동시 요청이 몰리면 스레드가 선형으로 증가 → **백프레셔 부재**. 최악의 경우 서버 자체가 죽는다.
- **task 상태를 인메모리 dict에 저장.** evict가 없어 프로세스 수명 내내 누적(누수) + 워커를 늘리는 순간 상태 폴링이 깨진다.
- 관측 수단 없음(Phase 1에서 백엔드만 계측된 상태).

**작업의 성질**: 파이프라인 소요 시간의 대부분은 **외부 OpenAI API 호출 대기**이며, Google FactCheck API 호출이 더해진다. 로컬 CPU 연산은 전처리(KoNLPy 문장 분리) 정도로 비중이 작다. 즉 **명백한 I/O 바운드**이고, 이는 "스레드를 늘려서" 푸는 문제가 아니라 "대기 중인 작업이 자원을 점유하지 않게" 푸는 문제다.

> 참고: 2026-06-30 진단 메모에는 파이프라인 요소로 "ChromaDB 임베딩"이 적혀 있으나, **현 코드에는 벡터 저장소가 없다**(`requirements.txt`에 관련 의존성 없음, `.gitignore` 잔재만 존재). I/O 바운드라는 결론은 LLM 호출만으로 이미 성립하므로 결정 자체는 영향받지 않는다.

## 결정 (Decision)

**FastAPI + gunicorn(`UvicornWorker`) 조합으로 전환**한다. 구체적으로:

1. **서버 교체**: `app.run()` → `gunicorn app:app -k uvicorn.workers.UvicornWorker --workers 2 --timeout 120` (`Dockerfile:20`). gunicorn이 프로세스 관리(마스터-워커, 재기동)를, uvicorn이 ASGI 이벤트 루프를 담당한다.
2. **raw Thread 제거 → BackgroundTasks + 세마포어 백프레셔**: `background_tasks.add_task(_run_pipeline_task, ...)`로 위임하고, 래퍼 코루틴이 `asyncio.Semaphore(MAX_CONCURRENT_ANALYSES)` 를 획득해야 진입한다(`routes/analyze.py:43,147`). 기본 상한 **5/워커** → 전체 동시성 = 5 × 워커 수. 초과 요청은 거절이 아니라 **PENDING으로 대기**한다.
3. **동기 파이프라인은 스레드로 오프로드**: `anyio.to_thread.run_sync(_run_pipeline, ...)`로 이벤트 루프를 막지 않는다(`routes/analyze.py:151`).
4. **task 저장소 이전**: 인메모리 dict → Redis(TTL) — 별도 결정이므로 [ADR 003](003-task-store-redis.md)으로 분리.
5. **계측 무료 획득**: `prometheus-fastapi-instrumentator`로 `/metrics` 노출 + 커스텀 게이지 `ACTIVE_ANALYSES`/`WAITING_ANALYSES`(백프레셔 관측용).

### 보류한 것 — Step 4 "파이프라인 내부 async 전환" (TS-003)

원래 계획에는 `requests` → `httpx.AsyncClient` 전환으로 파이프라인 자체를 코루틴화하는 단계가 있었으나 **과설계로 판단해 보류**했다.

근거: 세마포어가 동시 실행을 **워커당 5로 이미 바운드**하고 있다. async 전환의 이득은 "대기 중인 작업이 스레드를 점유하지 않는 것"인데, 상한이 5면 점유되는 스레드도 최대 5개다. 수백~수천 동시성에서야 의미 있는 최적화를 5에서 하는 것은 **코드 복잡도만 늘리고 측정 가능한 이득이 없다.** 상한을 크게 올려야 할 부하가 실제로 관측되면 그때 재검토한다.

## 대안 비교 (Alternatives)

| 대안 | 동시성 모델 | 백프레셔 | 마이그레이션 비용 | 운영 추가 요소 | 판단 |
|---|---|---|---|---|---|
| **FastAPI + uvicorn/gunicorn (채택)** | ASGI 이벤트 루프 + 워커 프로세스 | **언어 차원 지원**(asyncio.Semaphore) | 중간(라우팅·검증 재작성) | 없음 | ✓ I/O 바운드에 정합, 계측·검증 무료 |
| Flask 유지 + gunicorn(sync/gthread) | 프로세스 × 스레드 고정 풀 | 워커 수로 간접 제한 | **가장 낮음**(서버만 교체) | 없음 | △ 개발서버 문제는 풀리나 raw Thread·dict 누수는 그대로 |
| Flask + gevent/eventlet | 그린 스레드(몽키패칭) | 풀 크기로 제한 | 낮음 | 없음 | ✗ 몽키패칭이 KoNLPy(JVM 연동)·requests 스택과 충돌 위험, 디버깅 난이도 급증 |
| Celery + 브로커(RabbitMQ/Redis) | 별도 워커 프로세스 | **큐가 곧 백프레셔** | 높음 | **브로커 컨테이너 + 워커 컨테이너** | ✗ 모델상 가장 정석이나 t2.micro 메모리 예산 초과 → [ADR 006](006-why-not-full-msa.md)과 같은 논리로 기각 |

**선택 이유 3줄 요약**
- Flask+gunicorn은 "개발 서버" 문제만 풀고 **무제한 스레드 생성·상태 누수는 그대로 남는다.** 진짜 결함 3개 중 1개만 해결.
- Celery는 교과서적 정답이지만 컨테이너 2개(브로커+워커)를 요구한다. 물리 메모리가 이미 초과된 노드에서 **비용이 이득을 넘는다.**
- FastAPI는 **백프레셔를 프레임워크 밖(asyncio 표준)에서 5줄로** 얻고, 계측(`/metrics`)과 요청 검증(Pydantic)이 덤으로 따라온다.

### 왜 "워커 2 × 세마포어 5"인가

| 축 | 값 | 근거 |
|---|---|---|
| gunicorn 워커 | 2 | vCPU 1이라 CPU 병렬 이득은 없음. **워커 1개 크래시 시 나머지가 받는 가용성**과 메모리(실측 128 MiB)의 절충 |
| 세마포어 | 5/워커 | LLM 호출 1건 ≈ 14초. 상한을 키우면 외부 API rate limit·비용에 먼저 부딪히고, 응답은 어차피 202 비동기라 대기가 사용자 체감을 악화시키지 않음 |

두 값 모두 **환경변수로 토글 가능**(`GUNICORN_WORKERS`, `MAX_CONCURRENT_ANALYSES`)하게 두었다. 세마포어 before/after 시연 시 `1000`(사실상 무제한) ↔ `5`로 바꿔 비교한다(`docker-compose.prod.yaml:83,92`).

## 트레이드오프 (Consequences)

**얻는 것**
- 무제한 스레드 생성 제거 → **부하 시 서버가 스스로 죽지 않는다**(사용자 가치: 동시 분석 요청이 몰려도 서비스가 유지됨).
- 백프레셔가 **관측 가능한 형태**로 존재(`ACTIVE_ANALYSES`/`WAITING_ANALYSES` 게이지) → 튜닝 근거가 감이 아니라 그래프.
- 멀티 워커 전환의 전제 확보(단, 상태 공유는 ADR 003이 담당).
- Pydantic 요청 검증으로 잘못된 페이로드가 파이프라인까지 내려가지 않음.

**감수하는 것**
- **서버 구현체 교체는 "인터페이스가 같아도" 안전하지 않다.** 옛 Flask가 조용히 무시하던 JDK HttpClient의 `Upgrade: h2c` 헤더를 uvicorn/h11이 거부해 **첫 실전 호출이 422로 실패**했다(troubleshooting 사례 12). 계약이 코드에만 있고 명세가 없었던 것이 근본 원인 → 부채 #4, Phase 10 계약 테스트로 해소 예정.
- 동기 함수를 `to_thread`로 감싸는 **혼합 모델**이라, 어느 코드가 루프 위에서 도는지 항상 의식해야 한다. `notify_spring`이 `time.sleep`을 쓰므로 반드시 스레드 안에서 호출해야 한다는 제약이 대표적(`callbacks.py:29-30` 주석으로 고정).
- 워커가 2개이므로 **프로세스 로컬 상태를 두는 순간 버그**다. 세마포어도 워커당 1개이므로 "전체 동시성 = 5 × 워커 수"임을 튜닝 시 잊으면 안 된다.

## 검증 결과

- **기능**: EC2 배포 후 e2e — 텍스트 분석 제출 → ANALYZING → **20초 만에 DONE** → 결과 200 (2026-07-11, 사례 12 해결 후).
- **백프레셔**: `MAX_CONCURRENT_ANALYSES` 1000 ↔ 5 토글 + `MOCK_DELAY_SECONDS`로 슬롯 점유를 인위 연장해 Grafana에서 **active 게이지가 5에서 클리핑되고 waiting이 쌓이는 형태**를 관측(Phase 2 종료 시점).
- **메모리**: 워커 2 기준 실측 **128 MiB**(`mem_limit: 384m`) — LLM 호출이 I/O 바운드라 증가 요인이 적음을 확인.
- **부하**: MOCK 모드 500 동시 사용자에서 AI 엔진 측 병목 없음(백엔드 HikariCP가 지배적이었고, 그것은 [Phase 8](../benchmark-method.md)에서 해결).

## 후속 (Follow-up)

- 파이프라인 내부 async 전환(Step 4)은 **동시성 상한을 크게 올려야 하는 부하가 실측될 때** 재검토.
- 서비스 간 API 계약 명세 + 계약 테스트 → Phase 10 (사례 12 재발 방지).
- correlation id를 백엔드 → AI 엔진까지 전파 → Phase 0′-B ②.
