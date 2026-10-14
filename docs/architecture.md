# 뉴스 렌즈 — 소프트웨어 아키텍처

> 작성일: 2026-08-01 (Phase 0′ 트랙 A)
> 표기법: **C4 모델** Level 1~3 + 품질 속성 시나리오(ADD)
> 관련 문서: [ADR 목록](adr/) · [서비스 간 API 계약](api-contract-internal.md) · [측정 방법론](benchmark-method.md) · [트러블슈팅 로그](troubleshooting.md)

## 0. 이 문서의 목적

이 시스템이 **왜 이런 구조인지**를 기록한다. "무엇을 만들었나"(코드가 답함)가 아니라
**"어떤 품질 속성을 위해 어떤 대안을 버리고 이 구조를 골랐나"**를 남기는 것이 목적이다.

- **Level 1~3만 작성한다.** Level 4(클래스 다이어그램)는 IDE가 보여주므로 유지보수 비용만 크다.
- 각 결정의 **근거와 트레이드오프는 ADR**에, **실패 사례는 troubleshooting.md**에 분리해 기록한다.

---

## 1. C4 Level 1 — System Context

> 이 시스템은 누구를 위한 것이고, 바깥세상과 어떻게 닿는가.

```mermaid
flowchart TB
    user["뉴스 독자<br/>(웹 사용자)"]
    ext["크롬 확장<br/>(기사 페이지에서 즉시 분석)"]

    subgraph sys["뉴스 렌즈 (News Lens)"]
        core["기사·유튜브 여론의<br/>편향 분석 및 팩트체크"]
    end

    llm["외부 LLM API<br/>(요약·편향 라벨링·분석)"]
    yt["YouTube Data API v3<br/>(댓글 수집)"]
    naver["Naver News API<br/>(관련 기사)"]
    fc["Google FactCheck API<br/>(사실 검증)"]
    news["뉴스 사이트<br/>(본문 크롤링)"]

    user --> core
    ext --> core
    core --> llm
    core --> yt
    core --> naver
    core --> fc
    core --> news
```

**시스템 책임**: 사용자가 제출한 뉴스 기사(텍스트 / URL / 이미지)와 유튜브 영상에 대해
편향성 분석 · 팩트체크 · 여론 감정 분석 결과를 제공한다.

**외부 의존성의 특성**: 5개 외부 API가 모두 **네트워크 너머의 신뢰할 수 없는 자원**이다.
특히 LLM 호출은 수 초~수십 초가 걸린다 → **이 사실이 전체 아키텍처를 비동기로 만든 근본 원인**이다.

---

## 2. C4 Level 2 — Container

> 독립적으로 배포·확장되는 실행 단위. **이 문서의 핵심 다이어그램.**

```mermaid
flowchart TB
    subgraph client["클라이언트"]
        fe["frontend<br/>React + nginx<br/>:80"]
    end

    subgraph app["애플리케이션"]
        be["backend<br/>Spring Boot 3.5 / Java 17<br/>:8080"]
        ai["ai-engine<br/>FastAPI + gunicorn/uvicorn<br/>:5000"]
        yai["youtube-ai<br/>FastAPI<br/>:8000"]
    end

    subgraph data["저장소"]
        db[("mysql 8.0<br/>기사·분석결과·캐시")]
        rd[("redis 7<br/>task 상태 (TTL)")]
    end

    subgraph obs["관측"]
        prom["prometheus"]
        graf["grafana :3000"]
    end

    fe -->|"REST /api/v1/*"| be
    be -->|"① POST /analyze (비동기 제출)"| ai
    ai -->|"② POST /api/v1/internal/callback (결과 푸시)"| be
    be -->|"POST /analyze/youtube"| yai
    be --- db
    ai --- rd
    prom -.->|"scrape /actuator/prometheus"| be
    prom -.->|"scrape /metrics"| ai
    graf --> prom
```

### 컨테이너 명세

| 컨테이너 | 기술 | 책임 | 상태 저장소 | 메모리 실측 / 상한 |
|---|---|---|---|---|
| `frontend` | React + nginx | 정적 서빙, 분석 상태 폴링 UI | 없음 | 4 MiB / 64m |
| `backend` | Spring Boot 3.5, Java 17 | 요청 접수, 크롤링·OCR·전처리, 상태 관리, 결과 영속화 | MySQL | **621 MiB** / 768m |
| `ai-engine` | FastAPI, gunicorn(UvicornWorker) × 2 | 요약·편향 라벨링·팩트체크 파이프라인, 결과 콜백 | Redis | 128 MiB / 384m |
| `youtube-ai` | FastAPI | 유튜브 댓글 감정·여론 분석 | 없음(무상태) | 28 MiB / 256m |
| `mysql` | MySQL 8.0 | 기사·분석결과·캐시·피드백 | — | ~370 MiB / 512m |
| `redis` | Redis 7 (영속성 off) | AI task 상태, `maxmemory 128mb` + `allkeys-lru` | — | 소량 / 160m |
| `prometheus`+`grafana` | 경량 스택 | 지표 수집·대시보드 | — | 경량 제한 적용 |

> **⚠️ 결정적 제약**: 실측 합계 **≈1,151 MiB > t2.micro 물리 메모리 1,024 MiB**.
> 이미 스왑에 의존하는 상태이며, **이것이 "서비스를 더 쪼개지 않는다"는 결정의 정량적 근거**다.
> → [ADR 006 — 왜 풀 MSA로 가지 않는가](adr/006-why-not-full-msa.md)

### 통신 방식과 그 이유

| 경로 | 방식 | 왜 |
|---|---|---|
| frontend → backend | 동기 REST + **상태 폴링** | 분석이 수 초~수십 초 → 요청을 붙잡아 둘 수 없음 |
| backend → ai-engine | **비동기 제출** (즉시 taskId 반환) | HTTP 스레드·DB 커넥션을 LLM 대기 시간 동안 점유하지 않기 위해 |
| ai-engine → backend | **HTTP 콜백** (fire-forward + 재시도) | 메시지 브로커 없이 결과를 밀어넣음 → [ADR 004](adr/004-callback-vs-message-broker.md) |
| backend ↔ mysql | JDBC (HikariCP max 15) | — |
| ai-engine ↔ redis | task 상태 TTL 저장 | 인메모리 dict는 누수 + 멀티워커에서 폴링이 깨짐 → [ADR 003](adr/003-task-store-redis.md) |

### 저장소 소유권 (Database per Service)

```
backend    → MySQL   (독점 소유)
ai-engine  → Redis   (독점 소유)
youtube-ai → 없음    (무상태)
```

**공유 DB 안티패턴 없음.** 각 서비스가 자기 저장소만 접근하며, 서비스 간 데이터는 반드시 API를 통한다.
이는 MSA의 핵심 요건 중 하나를 이미 충족한 상태다.

---

## 3. C4 Level 3 — Component (backend 내부)

> 분석 파이프라인에 관여하는 컴포넌트만 표시. 전체 클래스 목록이 아니다.

```mermaid
flowchart TB
    subgraph ctrl["표현 계층"]
        ac["ArticleController<br/>/api/v1/articles/*"]
        ic["InternalController<br/>/api/v1/internal/callback"]
    end

    subgraph biz["비즈니스 계층"]
        as["ArticleService<br/>(Facade: 크롤링·OCR·전처리·제출)"]
        acs["AnalysisCallbackService<br/>(멱등 가드)"]
    end

    subgraph tx["트랜잭션 보조 (짧은 tx)"]
        asw["ArticleStatusWriter<br/>REQUIRES_NEW + CAS"]
        acw["AnalysisCacheWriter"]
    end

    subgraph adapter["외부 시스템 어댑터"]
        awc["AiWorkerClient<br/>@Async(aiWorkerExecutor)"]
        cs["CrawlerService"]
        ocr["OcrService (Tess4J)"]
        nns["NaverNewsService"]
    end

    subgraph sched["스케줄 작업"]
        sas["StuckAnalysisSweeper<br/>(재조정 안전망)"]
        scs["StorageCleanupScheduler<br/>(캐시·업로드 정리)"]
    end

    repo[("Repository / MySQL")]
    aie["ai-engine"]

    ac --> as
    as --> cs
    as --> ocr
    as --> acw
    as --> awc
    awc --> asw
    awc -->|"POST /analyze"| aie
    ic --> acs
    acs --> asw
    acs --> repo
    asw --> repo
    sas --> repo
    scs --> repo
    ac --> nns
```

### 컴포넌트 책임

| 컴포넌트 | 책임 | 적용된 패턴 |
|---|---|---|
| `ArticleService` | 입력 유형별(텍스트/URL/이미지) 접수 흐름 조율 | **Facade**, `afterCommit` 콜백(**Observer**) |
| `AiWorkerClient` | AI 엔진 호출 어댑터. **HTTP를 트랜잭션 밖에서 수행** | 헥사고날 Adapter, `@Async`(**Proxy**) |
| `ArticleStatusWriter` | 상태 전이 전용. `REQUIRES_NEW` 짧은 tx + **조건부 UPDATE(CAS)** | 프록시 경유 강제 |
| `AnalysisCallbackService` | 콜백 수신. `existsByArticleId` **멱등 가드** + `ARTICLE_ID` UNIQUE | **Idempotent Receiver** |
| `StuckAnalysisSweeper` | `@Scheduled`로 ANALYZING 정체 기사 감지 → FAILED 전이 | **Reconciliation / 보상 트랜잭션** |
| `StorageCleanupScheduler` | 만료 캐시(04:30)·오래된 업로드(04:40) 정리 | 자원 누수 방지 |

---

## 4. 핵심 시나리오 — 분석 요청의 전 생애주기

> 이 시퀀스가 시스템의 심장이다. **Phase 8·9의 모든 작업이 이 그림 위에 있다.**

```mermaid
sequenceDiagram
    participant FE as frontend
    participant BE as backend
    participant SW as ArticleStatusWriter
    participant DB as MySQL
    participant AI as ai-engine
    participant RD as Redis

    FE->>BE: POST /articles/analyze/url
    BE->>DB: Article 저장 (PENDING)
    BE-->>FE: 202 articleId (즉시 반환)
    Note over BE: afterCommit 후 @Async 제출

    BE->>SW: PENDING → ANALYZING (CAS, 짧은 tx)
    SW->>DB: 조건부 UPDATE
    BE->>AI: POST /analyze  ← 트랜잭션 밖 (Phase 8)
    AI->>RD: task 상태 PENDING (TTL)
    AI-->>BE: 202 taskId

    loop 3초 주기
        FE->>BE: GET /articles/{id}/status
        BE-->>FE: ANALYZING
    end

    Note over AI: 요약 → 라벨링 → 팩트체크<br/>세마포어로 동시 5개 제한
    AI->>RD: task 상태 DONE
    AI->>BE: POST /internal/callback (실패 시 1s→2s→4s 재시도)
    BE->>DB: 결과 저장 (멱등 가드) + DONE (CAS)
    BE-->>AI: 200

    FE->>BE: GET /articles/{id}/status
    BE-->>FE: DONE
    FE->>BE: GET /articles/{id}/result
    BE-->>FE: 200 분석 결과
```

### 이 흐름은 Choreography 기반 Saga다

중앙 조율자 없이 각 서비스가 로컬 트랜잭션을 수행하고 이벤트로 다음을 촉발한다.
2PC(분산 트랜잭션)를 쓰지 않으므로 **결과적 일관성(eventual consistency)** 모델이며,
그 대가로 아래 4가지를 직접 구현해야 했다.

| 분산 환경의 문제 | 적용한 패턴 | 구현 |
|---|---|---|
| 콜백이 **중복** 도착 | Idempotent Receiver | `existsByArticleId` + `ARTICLE_ID` UNIQUE |
| 상태 쓰기 **순서 역전** | Compare-And-Set | `updateStatusIfCurrent(WHERE status=?)` |
| 콜백 **전달 실패** | Retry + Exponential Backoff | 1s→2s→4s, 4xx는 즉시 포기 |
| 재시도도 **전부 실패** | Reconciliation (보상) | `StuckAnalysisSweeper` → FAILED 전이 |

> **핵심 관점**: 프로세스 안이라면 함수 호출 한 줄이었을 일이,
> 네트워크 경계를 넘는 순간 위 4개가 전부 필요해진다.
> 이것이 "서비스 분리의 진짜 비용"이며 [ADR 005](adr/005-service-decomposition-boundary.md)의 논지다.

---

## 5. Bounded Context 맵 (DDD)

> "어디서 자를 것인가"의 기준. 같은 용어가 다른 의미를 갖는 지점이 경계다.

```mermaid
flowchart LR
    subgraph c1["뉴스 분석 컨텍스트"]
        a1["Article = 본문 + 편향 분석 결과<br/>AnalysisResult, AnalysisSection<br/>SentenceAnalysis, AnalysisCache"]
    end
    subgraph c2["유튜브 여론 컨텍스트"]
        a2["Video / Comment<br/>Article 개념 없음<br/>YoutubeAnalysisRequest/Result"]
    end
    subgraph c3["피드백 컨텍스트"]
        a3["UserFeedback"]
    end
    subgraph c4["사용자 컨텍스트 (미구현)"]
        a4["User, UserHistory<br/>Article = '내가 읽은 기록'<br/>(본문 내용에 무관심)"]
    end

    c1 -. "articleId 참조" .-> c3
    c1 -. "Phase 6′에서 연결" .-> c4
    c2 -. "Phase 6′에서 연결" .-> c4
```

| 컨텍스트 | 현재 배치 | 비고 |
|---|---|---|
| 뉴스 분석 | `backend`(루트 패키지) + `ai-engine` | 시스템의 핵심 도메인 |
| 유튜브 여론 | `backend/youtube` + `youtube-ai` | **이미 package-by-feature로 분리됨** |
| 피드백 | `backend`(`FeedbackService`) | 작음 |
| 사용자 | 없음 | Phase 6′에서 신설 |

**관찰된 구조적 불일치**: 뉴스 분석은 *계층 우선*(`controller/`, `service/`, `domain/`), 유튜브는 *기능 우선*(`youtube/`) 구조다.
새 기능을 어디에 둘지 매번 판단이 필요하므로 **일관성 부채**로 기록한다.
→ 해소 시점: **Phase 6′ 직전** (User·JWT로 클래스가 늘기 직전이 이동 비용 대비 최적)

---

## 6. 품질 속성과 적용 전술

> 아키텍처의 본체. 기능이 아니라 **"어떻게 잘 하는가"**를 다룬다.

| 품질 속성 | 우선순위 | 적용한 전술 | 상태 |
|---|---|---|---|
| **신뢰성** | **1** | 멱등성 · CAS 상태전이 · 재시도(백오프) · 재조정 스위퍼 | 🟢 |
| **성능** | 2 | 비동기 디커플링(`@Async`) · 캐싱(Caffeine·AnalysisCache) · **HTTP를 tx 밖으로** | 🟢 |
| **확장성** | 2 | 백프레셔(세마포어 N=5, `CallerRunsPolicy`) · 커넥션 풀 튜닝 · ALB+EC2 2대 실증 | 🟢 |
| **자원 효율** | 3 | 바운드 캐시 · TTL · 스케줄 정리 · 컨테이너 `mem_limit` · `MaxRAMPercentage` | 🟢 |
| **관측 가능성** | 3 | Micrometer + Prometheus + Grafana · correlation id · 커스텀 카운터 | 🟡 서비스 간 전파 미완 |
| **장애 격리** | 4 | — | 🔴 **Circuit Breaker 미도입** (Phase 0′-B) |
| **보안** | 5 | — | 🔴 인증/인가 없음 (Phase 6′) |
| **변경 용이성** | 5 | 계층 분리, `global/` 횡단 관심사 분리 | 🟡 패키지 경계 불일치 |
| **테스트 용이성** | 5 | — | 🔴 계약 테스트 없음 (사례 12의 원인) |

**우선순위 근거**: 이 서비스의 사용자 가치는 "분석 결과를 확실히 받는 것"이다.
결과 유실은 사용자가 화면 앞에서 무한정 기다리게 만들고 LLM 호출 비용까지 낭비시킨다.
→ **신뢰성을 1순위로 두고 나머지를 그 아래 배치**했다.

---

## 7. 품질 속성 시나리오 (ADD 6요소)

> 추상적인 "-ility"를 **측정 가능한 요구사항**으로 변환한 것.
> 각 시나리오는 Phase 4′ 장애 주입 실험과 1:1 대응한다.

### QAS-1. 콜백 전달 실패 시 결과 유실 방지 — ✅ 달성

| 요소 | 내용 |
|---|---|
| 자극원 | AI 엔진이 분석을 완료한 시점 |
| 자극 | 백엔드가 순간 다운되어 콜백 전달 실패 |
| 환경 | 정상 운영 중 (EC2 t2.micro 단일 노드) |
| 대상 | 콜백 파이프라인 |
| 응답 | 1s→2s→4s 지수 백오프 재시도 → 그래도 실패 시 스위퍼가 임계시간 초과 감지 후 FAILED 전이 |
| 측정 | 결과 유실 0건, `ai_callback_retry_total` / `ai_callback_final_failure_total`로 관측 |

**검증 방법**: `docker stop newslens-backend` → 분석 요청 → AI 재시도 로그 관찰 → 복구 후 전달 성공 (Phase 4′)

### QAS-2. AI 엔진 장애의 연쇄 전파 차단 — 🔴 미달성

| 요소 | 내용 |
|---|---|
| 자극원 | 외부 LLM API 장애 |
| 자극 | ai-engine이 응답은 하되 극단적으로 느려짐 |
| 환경 | 정상 부하 |
| 대상 | backend의 `AiWorkerClient` |
| 응답 | 실패율 임계치 초과 시 회로 OPEN → 즉시 실패 반환 → **백엔드 스레드풀이 물리지 않음** → 30초 후 HALF_OPEN 탐색 |
| 측정 | 백엔드 가용성 유지, `resilience4j_circuitbreaker_state` 게이지 |

**현재 상태**: 회로 차단기 없음. AI 지연이 백엔드 `aiWorkerExecutor`(core4/max8/queue100)를 잠식할 수 있다.
→ **Phase 0′-B ①에서 도입, Phase 4′ 장애 주입으로 검증**

### QAS-3. 동시 부하에서 커넥션 고갈 방지 — ✅ 달성 (실측 완료)

| 요소 | 내용 |
|---|---|
| 자극원 | 다수 사용자 |
| 자극 | 동시 500스레드, 5,000 요청 |
| 환경 | EC2 t2.micro, MOCK 모드 |
| 대상 | HikariCP 커넥션 풀 |
| 응답 | HTTP 호출이 트랜잭션 밖에서 수행되어 커넥션 점유 시간이 짧게 유지됨 |
| 측정 | **에러율 8.58% → 0.00%, `hikaricp_connections_pending` 98 → 0, p95 23ms** |

**증거**: `benchmarks/phase8-hikaricp/` (차트 PNG · CSV · 재현 스크립트), [benchmark-method.md §4](benchmark-method.md)

### QAS-4. 장기 운영 시 메모리 안정성 — 🟡 부분 달성

| 요소 | 내용 |
|---|---|
| 자극원 | 시간 경과 |
| 자극 | 수일간 연속 운영 |
| 환경 | t2.micro (물리 1 GiB) |
| 대상 | 백엔드 JVM 힙 + 컨테이너 메모리 + 디스크 |
| 응답 | 모든 캐시가 bounded(TTL/최대크기), 만료 캐시·업로드 파일이 스케줄로 정리, 컨테이너가 `mem_limit` 상한 내에서 GC |
| 측정 | Grafana 힙 추세가 우상향하지 않을 것, `docker stats`가 상한 미만 유지 |

**잔여**: 부하 후 힙덤프 분석 + 스케줄러 첫 실행 로그 확인 (Phase 3 #9)

### QAS-5. 장애 탐지 시간 — 🔴 미달성

| 요소 | 내용 |
|---|---|
| 자극원 | 운영 중 이상 발생 |
| 자극 | 콜백 최종 실패 발생 / 힙 90% 초과 / HikariCP pending 급증 |
| 환경 | 무인 운영 (야간 포함) |
| 대상 | 알림 파이프라인 |
| 응답 | Prometheus Alertmanager가 임계 초과를 감지해 **5분 이내** 알림 발송 |
| 측정 | 발생 시각 → 알림 수신 시각 간격 |

**현재 상태**: 대시보드는 있으나 **사람이 봐야만 안다**. → Phase 4′에서 Alertmanager 도입

---

## 8. 아키텍처 결정 요약

| ADR | 결정 | 핵심 트레이드오프 |
|---|---|---|
| [001](adr/001-flask-to-fastapi.md) | AI 엔진 Flask → FastAPI | 마이그레이션 비용 ↔ ASGI 동시성·백프레셔 |
| [002](adr/002-monitoring-stack.md) | Prometheus + Grafana 자체호스팅 | 메모리 점유 ↔ 비용 0·완전한 제어 |
| [003](adr/003-task-store-redis.md) | task 상태 인메모리 dict → Redis(TTL) | 컨테이너 1개 추가 ↔ 누수 해소 + 멀티워커 상태 공유 |
| [004](adr/004-callback-vs-message-broker.md) | 메시지 브로커 없이 HTTP 콜백 + 재시도 | 신뢰성 직접 구현 ↔ 브로커 운영·메모리 비용 회피 |
| [005](adr/005-service-decomposition-boundary.md) | AI 엔진만 분리, 백엔드는 모놀리스 유지 | 분산 복잡도 ↔ 기술 스택·확장 특성 경계 일치 |
| [006](adr/006-why-not-full-msa.md) | **풀 MSA로 추가 분해하지 않음** | 서비스당 런타임 고정비 > 이득 (1,151 MiB > 1,024 MiB) |

> **보류/기각된 대안** (과설계 회피 판단):
> Step4 내부 async 전환(TS-003) · Transactional Outbox · SQLite 로컬 영속(TS-004) · CloudWatch 연계 · API Gateway

---

## 9. 알려진 제약과 부채

| # | 항목 | 영향 | 해소 계획 |
|---|---|---|---|
| 1 | 물리 메모리 초과(스왑 의존) | 성능 저하, 추가 서비스 불가 | Phase 5′ RDS 분리로 ~370 MiB 확보 |
| 2 | Circuit Breaker 없음 | AI 장애가 백엔드로 전파 가능 | Phase 0′-B ① |
| 3 | correlation id가 서비스 경계를 못 넘음 | 전 구간 요청 추적 불가 | Phase 0′-B ② |
| 4 | ~~서비스 간 API 계약이 코드에만 존재~~ | **사례 12(h2c 422)의 근본 원인** | 🟡 [계약 명세](api-contract-internal.md) 작성 완료(0′-A) → **계약 테스트는 Phase 10** |
| 5 | 인증/인가 없음 | 내부 콜백 엔드포인트가 무방비 | Phase 6′ |
| 6 | 패키지 경계 기준 불일치 | 신규 기능 배치 판단 비용 | Phase 6′ 직전 |
| 7 | 배포 전 과정 수동 | 검증 누락으로 인한 장애 유입 | Phase 10 |
| 8 | 스키마 변경이 수동 DDL | `ddl-auto: update`가 UNIQUE를 못 붙임 | Phase 6′ Flyway |
| 9 | Loki 로그 수집 보류 | 로그·지표 통합 탐색 불가 | 메모리 확보 후 |

---

## 10. 문서 갱신 규칙

- **구조가 바뀌면 이 문서를 같은 커밋에서 갱신한다.** 뒤늦게 몰아쓰면 신뢰도가 사라진다.
- 새 결정은 ADR을 **먼저** 쓰고 구현한다. 이미 내린 결정의 백필은 예외.
- 실패·시행착오는 이 문서가 아니라 `troubleshooting.md`에 시간순으로 남긴다.
