# ADR — 아키텍처 결정 기록 (Architecture Decision Records)

각 문서는 **하나의 결정**을 "맥락 → 결정 → **대안 비교** → 트레이드오프 → 검증 결과 → 후속" 순으로 기록한다.
목적은 결과가 아니라 **판단 근거를 남기는 것**이다. 몇 달 뒤의 우리와, 이 코드를 처음 보는 사람이 "왜 이렇게 했지"를 되묻지 않게 하는 것.

## 목록

| ADR | 결정 | 핵심 트레이드오프 | 상태 |
|---|---|---|---|
| [001](001-flask-to-fastapi.md) | AI 엔진 Flask → **FastAPI**(gunicorn+UvicornWorker) | 마이그레이션 비용 ↔ ASGI 동시성·세마포어 백프레셔 | 채택 |
| [002](002-monitoring-stack.md) | **Prometheus + Grafana** 자체호스팅(경량 스택) | 메모리 점유 ↔ 비용 0·완전한 제어 | 채택 |
| [003](003-task-store-redis.md) | task 상태 인메모리 dict → **Redis(TTL)** | 컨테이너 +160 MiB ↔ 누수 해소 + 멀티워커 상태 공유 | 채택 |
| [004](004-callback-vs-message-broker.md) | 메시지 브로커 없이 **HTTP 콜백 + 신뢰성 3겹** | 직접 구현량 ↔ 브로커 메모리·운영 비용 회피 | 채택 |
| [005](005-service-decomposition-boundary.md) | **AI 엔진만 분리**, 백엔드는 모놀리스 유지 | 분산 복잡도 ↔ 기술 스택·확장 특성 경계 일치 | 채택 |
| [006](006-why-not-full-msa.md) | **풀 MSA로 추가 분해하지 않음** | 서비스당 런타임 고정비 > 이득 (실측 1,151 MiB > 물리 1,024 MiB) | 채택 |

## 보류·기각된 대안 (과설계 회피 판단)

같은 값의 기록이다. **무엇을 하지 않기로 했는지**가 아키텍처를 규정한다.

| 대안 | 왜 안 했나 | 어디에 기록 |
|---|---|---|
| AI 파이프라인 내부 async 전환(Step 4) | 세마포어가 동시성을 5로 바운드 → 이득 미미 | [ADR 001](001-flask-to-fastapi.md) (TS-003) |
| Transactional Outbox / SQLite 로컬 영속 | 스위퍼가 이미 최후 안전망, 결과 복구는 9-4c의 몫 | [ADR 004](004-callback-vs-message-broker.md) (TS-004) |
| Redis Streams를 브로커로 사용 | ai-engine 전용 저장소의 소유권 경계가 깨짐 | [ADR 004](004-callback-vs-message-broker.md) |
| 백엔드 3분할 | 메모리 +130~430 MiB, 분해로만 풀리는 문제 없음 | [ADR 006](006-why-not-full-msa.md) |
| API Gateway | 외부 진입점이 사실상 1개 — 홉만 추가 | [ADR 006](006-why-not-full-msa.md) |
| CloudWatch 연계 | Prometheus+Grafana 가동 중, 중복 스택 | [ADR 002](002-monitoring-stack.md) 후속 |

## 작성 규칙

- **새 결정은 ADR을 먼저 쓰고 구현한다.** 이미 내린 결정의 백필은 예외(001·003·004·005는 백필).
- 대안 비교는 **표**로 쓴다. "검토했다"가 아니라 **어떤 축에서 어떻게 갈렸는지**가 남아야 한다.
- 실패·시행착오는 여기가 아니라 [troubleshooting.md](../troubleshooting.md)에 시간순으로 남긴다.
- 결정이 뒤집히면 문서를 지우지 말고 **상태를 `대체됨(Superseded by NNN)`으로 바꾼다.**

## 관련 문서

- [architecture.md](../architecture.md) — C4 모델 + 품질 속성 시나리오 (ADR들이 이 위에서 내려진 결정)
- [api-contract-internal.md](../api-contract-internal.md) — backend ↔ ai-engine 계약 (ADR 004의 재시도 정책이 여기 의존)
- [benchmark-method.md](../benchmark-method.md) — 측정 환경·기준
- [troubleshooting.md](../troubleshooting.md) — 시행착오 기록
