# 서비스 간 API 계약 — backend ↔ ai-engine

> 작성일: 2026-08-05 (Phase 0′-A)
> 대상: `backend`(Spring Boot) ↔ `ai-engine`(FastAPI) 내부 통신 3개 엔드포인트
> 관련: [architecture.md §4](architecture.md) · [ADR 004](adr/004-callback-vs-message-broker.md) · [ADR 001](adr/001-flask-to-fastapi.md) · [troubleshooting.md 사례 12](troubleshooting.md)

## 0. 이 문서가 존재하는 이유

**부채 #4 — "서비스 간 API 계약이 코드에만 존재한다"**를 해소하기 위한 문서다.

계약이 코드에만 있었을 때 실제로 일어난 일(사례 12):

> 호출 코드도, 페이로드 스키마도 바뀌지 않았는데 **AI 엔진의 서버 구현체를 Flask에서 uvicorn으로 교체한 것만으로** 첫 실전 호출이 422로 터졌다. JDK HttpClient가 자동으로 붙이는 `Upgrade: h2c` 헤더를 옛 Flask는 무시했고 uvicorn은 거부했기 때문이다.

즉 **계약은 JSON 필드 목록이 전부가 아니다.** 전송 계층 요구사항, 상태 코드의 의미, 멱등성 보장, 타이밍 제약이 모두 계약의 일부이고, 그중 하나라도 문서 밖에 있으면 교체·확장 시점에 사고가 된다. 이 문서는 그 전부를 명시한다.

**이 문서는 [Phase 10 계약 테스트의 입력](#9-계약-테스트-체크리스트-phase-10-입력)이다.** 명세 없이는 테스트를 쓸 수 없으므로 순서상 여기가 먼저다.

---

## 1. 계약 개요

| ID | 방향 | 엔드포인트 | 성격 |
|---|---|---|---|
| **C-1** | backend → ai-engine | `POST /analyze` | 비동기 제출 (즉시 202) |
| **C-2** | ai-engine → backend | `POST /api/v1/internal/callback` | 결과 푸시 (at-least-once) |
| **C-3** | backend/운영자 → ai-engine | `GET /status/{task_id}` | 상태 조회 (현재 미사용, 9-4c 예정) |

```mermaid
sequenceDiagram
    participant BE as backend
    participant AI as ai-engine
    BE->>AI: C-1 POST /analyze
    AI-->>BE: 202 { task_id, ... }
    Note over AI: 파이프라인 실행
    AI->>BE: C-2 POST /internal/callback (재시도 1s→2s→4s)
    BE-->>AI: 200 { success: true }
    Note over BE,AI: C-3 GET /status/{task_id} — 9-4c에서 사용 예정
```

---

## 2. 전송 계층 계약 (Transport) — **필수**

| 항목 | 요구사항 | 근거 |
|---|---|---|
| **HTTP 버전** | **HTTP/1.1 고정.** 클라이언트는 `Upgrade: h2c` 협상을 시도해서는 안 된다 | **사례 12** — uvicorn/h11은 h2c 업그레이드 미지원. 협상 헤더가 붙으면 **요청 파싱이 깨져 바디가 유실**되고 422가 난다 |
| Content-Type | `application/json` | — |
| 문자 인코딩 | UTF-8 | 한글 본문·결과가 오감 |
| 네트워크 | 내부 브리지 네트워크(`newslens-network`) 전용. 외부 노출 금지 | `/internal/*`은 인증이 없다(부채 #5) |

### HTTP/1.1 고정이 구현된 지점

```java
// RestClientConfig.java:24-26 — 이 3줄이 계약 조항이다
HttpClient httpClient = HttpClient.newBuilder()
        .version(HttpClient.Version.HTTP_1_1)
        .build();
```

> ⚠️ **새 HTTP 클라이언트를 추가하거나 교체할 때 이 설정이 누락되면 사례 12가 그대로 재발한다.** JDK `HttpClient`의 기본값은 HTTP/2이며, 평문 `http://` 대상에 대해 **자동으로** h2c 업그레이드를 시도한다. 명시적으로 끄지 않으면 켜져 있다.

---

## 3. C-1 — `POST /analyze` (backend → ai-engine)

**구현**: 송신 `AiWorkerClient.submitAnalysis` / `AiAnalyzeRequest` · 수신 `routes/analyze.py::analyze` / `AnalyzeRequest`

### 요청 본문

| 필드 | 타입 | 필수 | 설명 |
|---|---|:--:|---|
| `article_id` | integer | ✅ | 백엔드 기사 PK. **콜백에서 그대로 되돌아와야 한다** |
| `text` | string | ✅ | 분석 대상 본문. URL 입력이면 크롤링된 HTML, 이미지면 OCR 결과 |
| `input_type` | string | ✅ | `TEXT` \| `URL` \| `IMAGE`. AI는 `URL`일 때만 HTML 전처리(`is_html=True`) |
| `source_url` | string | ❌ | **송신되지만 AI가 사용하지 않음** → [§8 계약 불일치](#8-알려진-계약-불일치와-미명세-항목) |

```json
{
  "article_id": 1234,
  "text": "정부는 오늘 ...",
  "input_type": "URL",
  "source_url": "https://news.example.com/article/1"
}
```

### 응답

| 코드 | 조건 | 본문 |
|---|---|---|
| **202** | 접수 성공 | `{"task_id": "<uuid>", "article_id": 1234, "status": "PENDING", "message": "분석이 시작되었습니다."}` |
| **400** | `article_id` 없음 / `text`가 비었거나 공백뿐 | `{"detail": "..."}` |
| **422** | 스키마 불일치 (Pydantic 검증 실패) | `{"detail": [{"type": "missing", "loc": [...], ...}]}` |

**202의 의미**: "분석을 **접수**했다"이지 "시작했다"가 아니다. 동시 실행이 상한(`MAX_CONCURRENT_ANALYSES`, 기본 5/워커)에 도달하면 세마포어 앞에서 `PENDING`으로 **대기**한다. 백엔드는 202를 받는 즉시 호출을 끝내고, 결과는 C-2로 받는다.

### 백엔드 측 실패 처리

`RestClientException`(연결 실패·4xx·5xx) 발생 시 → `ANALYZING → FAILED` **조건부 전이**(CAS). 이미 다른 상태면 덮지 않는다.

---

## 4. C-2 — `POST /api/v1/internal/callback` (ai-engine → backend)

**구현**: 송신 `callbacks.py::notify_spring` · 수신 `InternalController.callback` → `AnalysisCallbackService.handleCallback` / `AiCallbackRequest`

> **필드 명명 규칙: 전부 `snake_case`.** 백엔드 DTO가 `@JsonProperty`로 명시적 매핑한다.
> 프론트엔드 응답의 camelCase 전환은 **이 계약과 무관**하다 — 내부 계약은 snake_case를 유지한다.

### 4-1. 성공 콜백 (`status: "DONE"`)

| 필드 | 타입 | 필수 | 백엔드 매핑 |
|---|---|:--:|---|
| `article_id` | integer | ✅ | 조회 키. 없으면 처리 불가 |
| `status` | string | ✅ | `"DONE"` |
| `topic` | string | | `AnalysisResult.title` |
| `key_facts` | string[] | | JSON 문자열로 직렬화 저장 |
| `keywords` | string[] | | JSON 문자열로 직렬화 저장 |
| `bias_label` | string | | `left` \| `right` \| `neutral` \| `uncertain` |
| `bias_confidence` | number | | Double → Float 변환 |
| `bias_reason` | string | | |
| `bias_score` | number | | |
| `total_score` | integer | | `round((1 - bias_score) × 100)` — **AI가 계산해서 보낸다** |
| `emotion_neutrality` | number | | |
| `fact_ratio` | number | | Google FactCheck 결과 우선, 없으면 CoT 기반 |
| `fact_check_reason` | string | | |
| `cot_emotion_reason` | string | | |
| `sections` | object[] | | → `AnalysisSection` 다건 저장 |
| `highlighted_sentences` | object[] | | → `SentenceAnalysis` 다건 저장 |

**`sections[]` 요소**

| 필드 | 타입 |
|---|---|
| `topic` | string |
| `bias_label` | string |
| `confidence` | number |
| `reason` | string |
| `step1_biased_expressions` | string[] |
| `step2_neutral_expressions` | string[] |
| `step3_judgment` | string |

**`highlighted_sentences[]` 요소**

| 필드 | 타입 | 백엔드 매핑 |
|---|---|---|
| `sentence` | string | `sentenceText` |
| `type` | string | `highlightType` |
| `score` | number | `highlightScore` |
| `reason` | string | `highlightReason` |

> **누락 허용 규칙**: `article_id`·`status`를 제외한 모든 필드는 **누락 시 null/빈 값으로 처리**되며 콜백은 성공한다. `sections`·`highlighted_sentences`는 null이거나 비면 하위 엔티티를 저장하지 않고 넘어간다. 즉 **부분 결과도 DONE으로 수용**한다 — 분석 일부가 비어도 사용자에게 아무것도 못 주는 것보다 낫다는 판단.

### 4-2. 실패 콜백 (`status: "FAILED"`)

```json
{ "article_id": 1234, "status": "FAILED", "error": "OpenAI API timeout" }
```

백엔드 동작: `Article.status = FAILED`로 전이하고 **결과는 저장하지 않는다.** `error`는 로그로만 남는다(현재 DB 미저장).

### 4-3. 응답 계약

| 코드 | 조건 | 본문 | **AI의 해석** |
|---|---|---|---|
| **200** | 정상 처리 **또는 중복 콜백 무시** | `{"success": true, "data": null, "message": "콜백 처리 완료"}` | 성공 → 재시도 종료 |
| **404** | `article_id`에 해당하는 기사 없음 (`ARTICLE_001`) | 전역 에러 응답 | **영구 실패 → 즉시 포기** |
| **4xx** | 스키마 불일치 등 | — | **영구 실패 → 즉시 포기** |
| **5xx** | 백엔드 내부 오류 | — | **일시 장애 → 재시도** |
| (연결 실패) | 백엔드 다운·네트워크 오류 | — | **일시 장애 → 재시도** |

> **AI는 응답 본문을 읽지 않는다.** `resp.status_code < 400`만으로 성공을 판정한다(`callbacks.py:36`). 따라서 `ApiResponse` 봉투(`success`/`data`/`message`)는 **이 계약에서 실질적 의미가 없다** → [§8](#8-알려진-계약-불일치와-미명세-항목).

---

## 5. C-3 — `GET /status/{task_id}` (ai-engine)

**구현**: `routes/status.py::get_status`

| 코드 | 본문 |
|---|---|
| **200** | `{"task_id", "article_id", "status", "result", "error", "created_at", "updated_at"}` |
| **404** | `{"detail": "태스크를 찾을 수 없습니다."}` — 존재하지 않거나 **TTL(1시간) 만료** |

`status` ∈ `PENDING` \| `ANALYZING` \| `DONE` \| `FAILED`. 타임스탬프는 UTC ISO-8601.

> **현재 백엔드는 이 엔드포인트를 호출하지 않는다.** `task_id`를 저장하지 않기 때문이다(로그로만 남김). 9-4c에서 `task_id` 저장 + 폴링으로 **유실 결과 복구**를 구현할 때 사용된다.

---

## 6. 상태 코드 계약 — 재시도 정책의 근거

**이 절이 계약에서 가장 중요하다.** [ADR 004](adr/004-callback-vs-message-broker.md)의 재시도 정책이 전적으로 여기에 의존한다.

| 응답 | 의미 | 송신 측 행동 |
|---|---|---|
| **2xx / 3xx** | 처리 완료 | 종료 |
| **4xx** | **"다시 보내도 결과가 같다"** | **즉시 포기** (재시도 금지) |
| **5xx / 네트워크 오류** | **"지금은 안 되지만 나중엔 될 수 있다"** | 지수 백오프 재시도 |

> **수신 측의 의무**: 일시적 장애를 4xx로 응답해서는 안 된다. 4xx는 **"영원히 실패한다"는 선언**이며, 송신 측은 그 말을 믿고 결과를 버린다.
> 반대로 **영구적 실패를 5xx로 응답해서도 안 된다.** 무의미한 재시도로 지연만 늘고 로그가 오염된다.

**설계 검증 — 404(ARTICLE_NOT_FOUND)를 4xx로 두는 것이 옳은가?**

옳다. `submitAnalysis`는 기사 저장 트랜잭션의 `afterCommit` 시점에 호출되므로, C-1을 보낼 때 기사는 **이미 커밋되어 있다**. 따라서 콜백 시점의 404는 "아직 안 보임"이 아니라 "정말 없음"(삭제됨 등)이며, 재시도해도 결과가 같다. → **즉시 포기가 정확한 동작.**

**실증**: 사례 12의 h2c 버그가 정확히 422였고, 즉시 포기 덕분에 실패가 7초 뒤가 아니라 **즉시** 드러났다.

---

## 7. 멱등성 · 타이밍 계약

### 7-1. 멱등성 (C-2)

> **백엔드는 같은 `article_id`에 대한 콜백이 몇 번 도착해도 안전해야 한다.**

| 층 | 구현 |
|---|---|
| 애플리케이션 | `analysisResultRepository.existsByArticleId()` → 존재하면 **로그만 남기고 200 반환** |
| DB | `analysis_results.ARTICLE_ID` UNIQUE 제약 (`@OneToOne`이 자동 생성) |

**중복 콜백에도 200을 반환한다**는 점이 계약의 핵심이다. 409나 4xx를 반환하면 정상적인 재시도가 "실패"로 기록되어 지표가 오염된다.

> **이것이 재시도의 전제 조건이다.** 수신이 멱등하지 않으면 재시도는 중복 INSERT를 만드는 공격이 된다. at-least-once 전달을 도입할 때 멱등성은 선택이 아니다.

**멱등 가드는 상태 판정보다 앞선다**: 결과가 이미 존재하면 뒤늦게 도착한 `FAILED` 콜백도 무시된다. 완료된 분석이 지연된 실패 통지로 뒤집히지 않는다.

### 7-2. 타이밍 계약 — 세 숫자의 순서가 불변식이다

| 파라미터 | 값 | 위치 |
|---|---:|---|
| 콜백 재시도 총 소요 | **7초** (1+2+4) | `CALLBACK_MAX_RETRIES=3`, `CALLBACK_RETRY_BASE_SECONDS=1` |
| 스위퍼 stuck 임계 | **10분** | `analysis.sweeper.stuck-minutes` (스윕 주기 1분, 배치 100건) |
| AI task TTL | **1시간** | `TASK_TTL_SECONDS=3600` |

```
재시도 7초  <<  스위퍼 임계 10분  <<  task TTL 1시간
   (②)              (③)                (C-3 조회 가능 창)
```

이 **부등호가 계약의 불변식**이다.

- **재시도 < 스위퍼 임계**: 재시도가 끝나기 전에 스위퍼가 FAILED로 전이하면, 뒤늦게 성공한 콜백이 멱등 가드에 걸리지 않고 DONE으로 되돌린다(상태 플래핑). 7초 ≪ 10분이므로 충분히 안전.
- **스위퍼 임계 < TTL**: 9-4c에서 스위퍼가 `/status`를 폴링해 결과를 복구하려면, 그 시점에 task가 **아직 살아 있어야** 한다. 10분 ≪ 1시간이므로 여유 있음.

> ⚠️ **어느 한 값을 바꾸면 나머지 둘과의 순서를 반드시 재검토한다.** 특히 재시도 횟수를 늘리면(예: `MAX_RETRIES=8` → 총 255초) 스위퍼 임계와의 간격이 좁아진다.

---

## 8. 알려진 계약 불일치와 미명세 항목

> 명세를 쓰는 과정에서 발견한 것들이다. **문서화의 실익이 여기서 나온다** — 코드만 봐서는 "의도인지 사고인지" 구분되지 않던 것들이 드러났다.

| # | 항목 | 현 상태 | 판단 | 조치 |
|---|---|---|---|---|
| 1 | **`source_url` 무시** | 백엔드는 C-1에 `source_url`을 보내지만 AI의 `AnalyzeRequest`에 해당 필드가 없어 **조용히 버려진다**(FastAPI 기본이 추가 필드 무시) | 🟡 무해하나 **오해 유발** — 보내는 쪽은 쓰인다고 믿는다 | AI가 실제로 쓸 계획이 없다면 **송신 측에서 제거**. 유지한다면 "예약 필드"로 명시 |
| 2 | **`task_id` 미전달·미저장** | C-1 응답의 `task_id`를 백엔드가 **로그로만 남기고 버린다**. C-2에도 `task_id`가 없다 | 🔴 **9-4c(결과 복구)의 선행 조건 미충족** | `Article` 또는 보조 테이블에 저장 + C-2 페이로드에 `task_id` 추가 |
| 3 | **C-1 호출 타임아웃 없음** | `aiRestClient`에 connect/read 타임아웃 미설정 → **JDK HttpClient 기본은 무한 대기** | 🔴 AI가 응답만 안 하면 `aiWorkerExecutor` 스레드가 **영구 점유**된다 (QAS-2가 미달성인 이유의 절반) | **Phase 0′-B ①**에서 Circuit Breaker와 **함께** 타임아웃 명시 |
| 4 | **응답 봉투 미사용** | 백엔드는 `ApiResponse{success,data,message}`를 반환하나 AI는 상태 코드만 본다 | 🟢 의도된 단순함 | 유지. 단 **`success:false` + 200 조합을 만들면 안 된다** — AI가 성공으로 오판 |
| 5 | **`/internal/*` 인증 없음** | 내부망 전용이라는 전제에만 의존 | 🔴 부채 #5 | Phase 6′ |
| 6 | **`error` 미저장** | FAILED 콜백의 `error`가 로그로만 남음 | 🟡 원인 추적이 로그 보존기간에 종속 | 선택 — `Article`에 실패 사유 컬럼 검토 |

---

## 9. 계약 테스트 체크리스트 (Phase 10 입력)

이 명세를 자동 검증으로 옮길 항목이다. **위 §2·§6·§7이 핵심이며, 스키마 검증만으로는 사례 12를 못 잡는다.**

**전송 계층 (사례 12 재발 방지 — 최우선)**
- [ ] 백엔드가 C-1 요청 시 **`Upgrade`/`HTTP2-Settings` 헤더를 보내지 않는다**
- [ ] 실제 uvicorn 인스턴스를 띄우고 백엔드 `aiRestClient`로 호출 → **바디가 온전히 도착**한다 (TestClient·curl은 이 조합을 재현하지 못한다)

**C-1 스키마**
- [ ] 필수 3필드 요청 → 202 + `task_id` 반환
- [ ] `article_id` 누락 → 400 / `text` 공백 → 400
- [ ] 정의되지 않은 추가 필드 포함 → **202** (무시하고 수용)

**C-2 스키마·동작**
- [ ] DONE 전체 필드 → 200, 결과·섹션·문장 저장 확인
- [ ] DONE 최소 필드(`article_id`,`status`)만 → **200** (부분 결과 수용)
- [ ] FAILED → 200, `Article.status=FAILED`, 결과 미저장
- [ ] **같은 콜백 2회 → 둘 다 200**, 결과 행은 1개
- [ ] DONE 처리 후 FAILED 콜백 도착 → **무시**, DONE 유지
- [ ] 존재하지 않는 `article_id` → **404** (5xx 아님)

**상태 코드 의미 (재시도 정책 계약)**
- [ ] AI: 4xx 수신 → **재시도 0회**, `final_failure` 카운터 +1
- [ ] AI: 5xx 수신 → 3회 재시도, `retry` 카운터 +3
- [ ] AI: 연결 실패 → 3회 재시도 후 최종 실패

**타이밍 불변식**
- [ ] `재시도 총합 < 스위퍼 임계 < task TTL` 부등호를 **설정값에서 자동 검증**(값이 바뀌면 테스트가 깨지게)

---

## 10. 계약 변경 규칙

1. **필드 추가는 안전, 제거·의미 변경은 파괴적.** 양쪽 모두 정의되지 않은 필드를 무시하므로 추가는 하위호환이다. 제거·타입 변경·의미 변경은 **양쪽 동시 배포**가 필요하다.
2. **계약을 바꾸면 이 문서를 같은 커밋에서 갱신한다.** 코드만 바꾸면 부채 #4로 되돌아간다.
3. **전송 계층 설정(§2)은 스키마와 동등한 계약이다.** HTTP 클라이언트를 교체·추가할 때 HTTP/1.1 고정이 유지되는지 반드시 확인한다.
4. **§6의 상태 코드 의미를 임의로 바꾸지 않는다.** 재시도 정책 전체가 여기 의존한다.
5. 파괴적 변경이 불가피하면 `/api/v2/internal/...`로 분리하고 전환 기간 동안 병행 운영한다(Phase 6′ API 버전 정책과 연계).
