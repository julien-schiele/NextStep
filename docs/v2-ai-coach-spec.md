# v2 — AI Workout Generator ("AI Coach")

Status: **in progress** (done: P1–P5, `AIUsageLog`, `TokenBudgetGuard`, credit-exhausted handling, L1 throttling, `WorkoutGeneratorService` (grounding, prompts, schemas, OpenAI call, validation), `AIProgramDraft` and the 3 endpoints; next: frontend; see `backend/apps/ai_coach/README.md`) · Branch: `feat/v2-ai-coach` · Conventions: see `CLAUDE.md`

## Diagrams

PlantUML files in `backend/apps/ai_coach/specs/` (render with the `plantuml-server` service on :8080 or an IDE plugin; UTF-8):

| File | Shows |
|---|---|
| `sequence_generate_program.puml` | `POST /api/ai/generate-program/` end to end: auth, L1, validation, SQL grounding, L4/L2/L3 reservation, OpenAI outcomes, validation, settlement, draft |
| `sequence_save_program.puml` | `POST /api/ai/save-program/`: draft lock, 404/409/410, private `Program` creation |
| `sequence_quota.puml` | `GET /api/ai/quota/` and `blocking_reason` precedence |
| `sequence_credit_exhausted.puml` | `insufficient_quota`: switch-off for everyone, single admin email, self-healing probe |
| `activity_token_budget.puml` | `TokenBudgetGuard.reserve()` decision flow |
| `state_ai_usage_log.puml` | `AIUsageLog.status` lifecycle and what counts as a generation |
| `database_ai_coach.puml` | AI Coach tables and their links to `User`, `Program`, `Exercise`, `django_cache` |
| `component_ai_coach.puml` | Components, implemented vs `<<planned>>` |

The global schema `backend/specs/database.puml` includes the v2 fields and `AIUsageLog`.

## 0. Summary

An authenticated user picks a goal, a level and a size (sessions per cycle × cycles). The backend sends OpenAI a compact catalog of **existing exercises pre-filtered in PostgreSQL** and gets back a **workout**: a training plan in the existing `Program.content` blueprint format (sessions → sequences → exercises, repeated over cycles with progression). The user previews it and can save it as a private `Program`, then enroll in it through the existing tracking flow.

Every call passes 4 cost guardrails and is logged in `AIUsageLog`. The model can only reference exercises that exist in the database.

Non-goals for v2: chat or multi-turn coaching, editing a generated workout, streaming, creating new exercises, async generation (Celery).

---

## 1. Prerequisites found in the current code (must land first)

| # | Gap | Why it blocks v2 | Change |
|---|---|---|---|
| P1 | `Exercise` has no goal or level data (only `practice_zone`, `resolution`) | The required SQL pre-filter by goal/level is impossible | Add `goals` (ArrayField of `Focus`) and `levels` (ArrayField of `Level`) to `Exercise`, plus GIN indexes. Backfill `exercises.json` (proposal in Appendix A) and update `upsert_exercises`. **Done; no equipment field.** The catalog is bodyweight only, so v2 has no equipment filter. |
| P2 | `exercises.json` uses `practice_zone: "climbing_wall"` (6 exercises: Limit Boulder, Hollow Body, Lock-Off, Dyno, Mantle, Heel Hook), which is in neither `PracticeZone` nor the Pydantic `PracticeZoneLiteral` | Content built from these exercises fails `ProgramDataValidator` | **Done.** `climbing_wall` is a data error. Replace **every** occurrence with `climbing_gym` in `exercises.json`, all 6 exercises included; no new choice. Program fixtures don't use it. `upsert_exercises` applies the fix on the next deploy. |
| P3 | `Program` has no owner; `ProgramViewSet.get_queryset()` returns `is_public=True` only | A saved AI workout would be invisible at `/programs/{id}` | **Done.** Add `Program.owner` (FK User, null = catalog, `on_delete=CASCADE`) and `Program.source` (`catalog`/`ai`, default `catalog`). Queryset becomes `Q(is_public=True) \| Q(owner=request.user)`. |
| P4 | `UserProgramSerializer.program` accepts any `Program` id | Once private programs exist, a user could enroll in someone else's | **Done.** Limit the field's queryset to `Q(is_public=True) \| Q(owner=request.user)`. `ProgramFiltersView` should apply the same filter. |
| P5 | No `CACHES` setting, so DRF throttling uses per-process LocMemCache; prod runs `gunicorn --workers 2` | Layer 1 limits would really be 2× the configured value | **Done.** Use a shared `DatabaseCache` (no Redis in the stack) and run `createcachetable` in `entrypoint.sh`. |

---

## 2. Authentication & access control

Reuse what already protects program details; add nothing new.

**Django**
- Authentication: the project default `apps.utils.authentication.JWTAuthenticationExcludeOptions` (JWT from `Authorization: Bearer`, `_at` cookie flow unchanged).
- All three AI views set `permission_classes = [permissions.IsAuthenticated]` explicitly. This is the same class `ProgramViewSet.get_permissions()` returns for safe methods, and it also matches the global default `IsAuthenticatedExcludeOptions`.
- Ownership: every query on `AIUsageLog` / `AIProgramDraft` is filtered by `user=request.user`. Another user's draft returns **404** (not 403) so its existence doesn't leak.
- The saved program is `is_public=False, owner=request.user`. After P3/P4, only its owner can see it or enroll in it.
- DRF order is unchanged: authentication → permission (401) → throttles (Layer 1) → handler.

**Next.js**
- Page `app/[locale]/(app)/ai-coach/page.tsx` exports `protectedPage(AiCoachPage)`, the same HOC as `programs/[id]/page.tsx`. A logged-out user is redirected to `/{locale}/?showAuthDialog=true`.
- Header entry: `<ProtectedLink href="/ai-coach">` in `components/layout/HeaderLinks.tsx`, like `programs` and `dashboard`.
- Server data via `fetchFromServer` (cookie forwarding + refresh), client mutations via `fetchFromClient`. No new auth code.

**Demo accounts** (`demo1..3@nextstep.com`, decision D1, **done**): they may generate, with their own limits (50 generations and 100,000 tokens per account per 24h) and their own global pool (`AI_DEMO_GLOBAL_DAILY_TOKEN_LIMIT`, 100,000), so demo usage never blocks real users. The full `seed_demo_data` run (not `--tracking-only`) deletes their `source=ai` programs; `AIUsageLog` rows are kept.

---

## 3. Data model — new app `apps/ai_coach/`

All models use `AbstractBaseUUID` + `AbstractTimeStamped` (`created_at`, `updated_at`).

### `AIUsageLog` (one row per generation attempt)

| Field | Type | Notes |
|---|---|---|
| `user` | FK User, `null=True`, `on_delete=SET_NULL` | SET_NULL so a deleted account's tokens still count toward the global 24h cap |
| `model_name` | Char(64) | value of `AI_MODEL_NAME` at call time |
| `prompt_tokens` | PositiveInteger, default 0 | from `usage.input_tokens`; **reserved estimate** while `pending` |
| `completion_tokens` | PositiveInteger, default 0 | from `usage.output_tokens` (includes reasoning tokens); while `pending`, reserved at `AI_MAX_OUTPUT_TOKENS` |
| `total_tokens` | PositiveInteger, default 0 | |
| `estimated_cost_usd` | Decimal(10, 6), default 0 | `prompt × AI_PRICE_INPUT_PER_1M_USD / 1e6 + completion × AI_PRICE_OUTPUT_PER_1M_USD / 1e6` |
| `status` | Char choices, indexed | `pending`, `success`, `invalid_output`, `truncated`, `provider_error`, `rejected` |
| `error_code` | Char(64), blank | e.g. `PROMPT_TOO_LARGE`, `AI_INVALID_OUTPUT` (debugging only) |
| `created_at` | from `AbstractTimeStamped` | rolling-window key |

Indexes: `(user, created_at)` and `(created_at)`.

Counting rules (rolling window = `created_at >= now() - 24h`):
- **Tokens used** = `Sum(total_tokens)` over all rows. `pending` rows count at their reservation; `rejected` rows are 0.
- **Generations used** = rows with status in `{pending, success, invalid_output, truncated}`, i.e. every call that reached or may reach the provider. `provider_error` (nothing billed) and `rejected` don't count.

### `AIProgramDraft` (server-side result; the client never sends workout content back)

`user` (FK, CASCADE) · `usage_log` (OneToOne `AIUsageLog`) · `language` (Char 8) · `request_params` (JSON) · `payload` (JSON: name, description, focus, level, focus_axes, realistic_if, not_realistic_if, **validated `content` blueprint**) · `expires_at` (now + 24h) · `saved_program` (FK Program, null).

Why a draft table: `save-program` takes only a `draft_id`. The client therefore cannot inject arbitrary content, and saving is idempotent.

### Changes to existing models (P1, P3)

- `Exercise`: `goals` (ArrayField of `Focus`) and `levels` (ArrayField of `Level`), both `default=list`. No equipment field: all exercises are bodyweight.
- `Program`: `owner`, `source`.
- Add the new enums to `SPECTACULAR_SETTINGS["ENUM_NAME_OVERRIDES"]` (`ProgramSourceEnum`, `AIUsageStatusEnum`).

---

## 4. Generation pipeline

### 4.1 SQL grounding (pre-filter)

```python
Exercise.objects
    .filter(goals__contains=[goal], levels__contains=[level])
    .order_by("slug")[:AI_MAX_CATALOG_EXERCISES]       # default 25
```
- Fewer than `AI_MIN_CATALOG_EXERCISES` (default 4) results → **422 `NOT_ENOUGH_EXERCISES`**, no LLM call, logged as `rejected`.
- Each catalog entry sent to the model holds only: id, name (in the request language via parler), resolution (`repetition` = reps, `duration` = seconds). Descriptions are left out to keep the context compact.

### 4.2 Exercise identifiers (`exercise_id`) — how hallucination is prevented

- The `exercise_id` values the model sees are **short per-request keys** (`E01`…`E25`). Server-side, each key maps to `Exercise.id` (UUID) and then to `slug`.
- Why not the raw UUID: one UUID is about 25 tokens. A 4×3×3 workout repeats up to 36 ids, so UUIDs alone would use most of the 1,200-token output cap (reasoning tokens are counted in it too) and about 600 tokens of the 1,500-token prompt cap.
- The structured-output schema is built per request with `exercise_id: Literal["E01", …, "E25"]`, so strict decoding cannot emit an id outside the catalog.
- Server validation still runs (defense in depth):
  1. every returned key is in the request's map;
  2. `Exercise.objects.filter(id__in=uuids).count() == len(set(uuids))`, re-checked against the DB;
  3. the built content runs through the existing `ProgramDataValidator` on an unsaved `Program` (schema, slug existence, climbing grouping rule, `duration_days`).

  Any failure → `invalid_output` / **422 `AI_INVALID_OUTPUT`** (tokens still count).

### 4.3 Structured output (Pydantic, strict)

`apps/ai_coach/schemas.py`. Dicts are not allowed in strict mode, so progression is a list.

```python
class AIItem(BaseModel):        exercise_id: CatalogKey; value: int          # bounds checked server-side by resolution
class AISequence(BaseModel):    items: list[AIItem]                          # 1–3
class AISession(BaseModel):     sequences: list[AISequence]                  # 1–3
class AIProgression(BaseModel): exercise_id: CatalogKey; increment: int      # 0–10
class AIWorkout(BaseModel):
    name: str                    # ≤ 60 chars, request language
    description: str             # ≤ 300 chars
    focus_axes: list[FocusAxisLiteral]   # 1–3, reuse apps/programs/schemas.py literal
    sessions: list[AISession]    # must equal sessions_per_cycle
    progression: list[AIProgression]     # ≤ 6
    realistic_if: list[str]      # ≤ 3 items, ≤ 100 chars
    not_realistic_if: list[str]  # ≤ 3 items, ≤ 100 chars
```
Server-side checks after parsing: lengths and counts as above, `value` within 1–50 for `repetition` and 5–300 for `duration`, and progression ids must appear in the sessions.

**Mapping to `Program.content`** (the model never chooses these fields): `version=1`, `session=i+1`, `focus=goal`, `practice_zone` taken from the DB exercise, `repeat.cycles` from the request, `repeat.progression = {slug: {increment, per_cycle: 1}}`.

### 4.4 Model call

- SDK: `openai` (pinned in `requirements.txt`). A single module, `apps/ai_coach/llm.py`, wraps the call; views and tests never import `openai` directly.
- Responses API with a strict JSON schema built from the Pydantic model (implemented in `llm.py`):
  ```python
  client = OpenAI(api_key=settings.OPENAI_API_KEY, timeout=settings.AI_REQUEST_TIMEOUT_S, max_retries=1)
  resp = client.responses.create(
      model=settings.AI_MODEL_NAME,                 # default "gpt-5.4-mini"
      instructions=system_prompt, input=user_prompt,
      text={"format": type_to_text_format_param(AIWorkoutForThisRequest)},  # dynamic model from 4.3, strict
      max_output_tokens=settings.AI_MAX_OUTPUT_TOKENS,   # 1200 (Layer 4)
      reasoning={"effort": settings.AI_REASONING_EFFORT},
      store=False,
  )
  AIWorkoutForThisRequest.model_validate_json(output_text)
  ```
  Not `responses.parse()`: it validates inside the SDK, so a truncated or malformed answer raises before `resp.usage` can be read and the billed tokens would not be recorded.
  If Chat Completions is used instead: `client.chat.completions.parse(response_format=…, max_completion_tokens=1200)`. `max_tokens` is the deprecated name for the same cap.
- Outcomes:
  - `resp.output_parsed` present → validate (4.2), then `success`.
  - `status == "incomplete"` with reason `max_output_tokens` → `truncated`, **502 `AI_OUTPUT_TRUNCATED`**.
  - Refusal or missing parse → `invalid_output`, 422.
  - Network, timeout, 5xx or an OpenAI rate limit (`rate_limit_exceeded`) → `provider_error`, **502 `AI_PROVIDER_ERROR`**.
  - **Credit exhausted**: OpenAI answers 429 with error code `insufficient_quota` (`openai.RateLimitError` with `e.code == "insufficient_quota"`; check the attribute against the pinned SDK).
    - It is settled as `provider_error` with `error_code = "INSUFFICIENT_QUOTA"`: 0 tokens, not counted as a generation.
    - The response is **503 `AI_DISABLED`** instead of 502. The account runs on prepaid credit without auto-recharge, so retrying cannot succeed until the credit is topped up.
    - **App-wide switch-off.** While an `INSUFFICIENT_QUOTA` row exists in the last `AI_CREDIT_EXHAUSTED_COOLDOWN_MINUTES` (default 30), `generate-program` answers 503 `AI_DISABLED` **before any work**, with no provider call and no reservation. `GET /quota/` reports `can_generate: false, blocking_reason: "AI_DISABLED"`, so the button is disabled for everyone instead of every user failing in turn.
    - The check is derived from `AIUsageLog`: no extra state, it survives restarts and stays auditable.
    - **Self-healing.** After the cooldown, the next request calls OpenAI again. If the credit was topped up it succeeds; otherwise a new `INSUFFICIENT_QUOTA` row restarts the cooldown. At worst one call per cooldown period hits OpenAI while the credit is empty.
    - **Alert.** When the `INSUFFICIENT_QUOTA` row is the first one in the cooldown window, send one email to `ADMIN_EMAIL` (existing setting; Mailhog in dev) saying the credit is exhausted. There is at most one email per cooldown period.
  - `OPENAI_API_KEY` empty → **503 `AI_DISABLED`** before any work.
- Prompt hygiene: no email or name in the prompt. Free-text `notes` is the only user-written input; it is wrapped in delimiters and labelled as data, not instructions. Prompt injection can at worst produce a bad but valid workout, because the output is schema-constrained and ids are validated.
- Never log prompts or completions. Log only `AIUsageLog` fields.

### 4.5 Prompt

- **System prompt** (constant, ~300 tokens, EN): role, output rules (use only catalog keys, respect the session/sequence limits, put climbing-gym exercises in one contiguous block per session, use realistic values per resolution), language to write name/description in, and a safety disclaimer tone.
- **User prompt**: goal, level, `sessions_per_cycle`, `cycles`, optional `notes` (≤ 200 chars), and the catalog as one line per exercise (`E07 | Pull-Up | repetition`).
- Expected size with 20 exercises: about 650–900 prompt tokens, well under the 1,500 cap.

---

## 5. Cost & token guardrails (4 layers)

Runtime order inside `POST /api/ai/generate-program/`:
`auth → L1 → input validation → build prompt → L4 (prompt size) → L2 → L3 → call (L4 output cap) → settle log`.

Layer 4's prompt check runs before Layers 2 and 3 because it is local and needs no lock; it also produces the reservation size those layers need.

| Layer | Rule | Response |
|---|---|---|
| **L1 — DRF throttling** | `AIBurstThrottle(UserRateThrottle)` scope `ai_burst` **5/min**; `AISustainedThrottle(UserRateThrottle)` scope `ai_sustained` **10/hour**. Rates go in `REST_FRAMEWORK["DEFAULT_THROTTLE_RATES"]`, applied only on `generate-program` via `throttle_classes`. Shared `DatabaseCache` (P5). | 429, `code: THROTTLED`, `Retry-After` header |
| **L2 — global circuit breaker** | Sum of `total_tokens` over the whole app in the last 24h, plus this call's reservation, must not exceed `AI_GLOBAL_DAILY_TOKEN_LIMIT` (default **50000**). | 429, `code: GLOBAL_DAILY_CAP_REACHED`, `Retry-After` |
| **L3 — per-user quota** | User's 24h tokens < `AI_USER_DAILY_TOKEN_LIMIT` (default **5000**) **and** generations < `AI_USER_DAILY_MAX_GENERATIONS` (default **3**). | 429, `code: USER_QUOTA_EXCEEDED`, `Retry-After` |
| **L4 — token caps** | Before the call: `tiktoken` count (`encoding_for_model(AI_MODEL_NAME)`, falling back to `o200k_base`) of system + user text plus a small per-message overhead must be ≤ `AI_MAX_PROMPT_TOKENS` (**1500**). On the call: `max_output_tokens=AI_MAX_OUTPUT_TOKENS` (**1200**). | 400, `code: PROMPT_TOO_LARGE` (no call) |

**Concurrency (L2 + L3).** Check-then-insert happens in one `transaction.atomic()` holding `pg_advisory_xact_lock(<ai_quota key>)`. Inside it, the view inserts the `pending` row with its reservation (`prompt_tokens = local count`, `completion_tokens = 1200`). Parallel requests therefore see each other's reservations, and the lock is released before the HTTP call. After the call, the row is updated with real `usage`. A `pending` row older than 10 minutes is settled as `provider_error` (keeping its reserved tokens) by the next quota check.

**Cap semantics.** The token check is `used + this reservation ≤ limit` for L2 and `used < limit` for L3.
- Typical generation: about 900 in + 600 out ≈ 1,500 tokens.
- With the defaults, a user gets their 3 generations (≈ 4,500 tokens). The app gets about 30 generations/day before the circuit breaker trips.
- A user can exceed 5,000 by at most one call (≤ 2,700 tokens). The global cap is never exceeded, because reservations are worst-case.

**Logging.** Pre-call rejections (L2, L3, L4, `NOT_ENOUGH_EXERCISES`) create a `rejected` row with 0 tokens, for observability. L1 rejections are not logged: DRF answers before the view runs.

**Notes.**
- `tiktoken` downloads its BPE file on first use. Pre-fetch it at image build: set `TIKTOKEN_CACHE_DIR` and warm the cache in the backend `Dockerfile`, so prod never depends on that download.
- The local count doesn't include the JSON-schema tokens OpenAI adds. That's acceptable: quotas use the real `usage.input_tokens`.

---

## 6. API

Error envelope for AI endpoints: `{"code": "<CODE>", "detail": "<translated message>"}`. `detail` is translated by the existing `Accept-Language` middleware and gettext, and it is what the frontend displays. `code` is stable and language-independent; it serves tests, logs and future clients, and the web frontend doesn't read it. AI exceptions are `APIException` subclasses with `default_code`; `throttled()` is overridden in the view so Layer 1 also returns `code: THROTTLED`.

### `GET /api/ai/quota/`
Auth required, not throttled, no LLM call.
```json
{
  "tokens_used": 1530, "tokens_limit": 5000,
  "generations_used": 1, "generations_limit": 3,
  "can_generate": true,
  "blocking_reason": null,
  "resets_at": "2026-12-16T09:12:00Z"
}
```
- `blocking_reason` is one of `USER_QUOTA_EXCEEDED`, `GLOBAL_DAILY_CAP_REACHED`, `AI_DISABLED` or `null`. Global token figures are never exposed.
- `AI_DISABLED` covers both an empty `OPENAI_API_KEY` and an exhausted OpenAI credit (see 4.4); it takes precedence over the other reasons.
- `resets_at` = oldest counted row in the window + 24h.

### `POST /api/ai/generate-program/`
Auth + L1 throttles.

Request:
```json
{ "goal": "general_fitness", "level": "beginner",
  "sessions_per_cycle": 3, "cycles": 2, "notes": "short on time, 30 min max" }
```
Validation: `goal` ∈ `Focus`, `level` ∈ `Level`, `sessions_per_cycle` 1–4, `cycles` 1–4, `notes` ≤ 200 chars (optional). The language comes from `Accept-Language`.

200:
```json
{
  "draft_id": "uuid", "expires_at": "…",
  "program": { "name": "…", "description": "…", "focus": "general_fitness", "level": "beginner",
               "focus_axes": ["general_strength"], "realistic_if": ["…"], "not_realistic_if": ["…"],
               "duration_days": 6, "content": { "...": "same shape as ProgramDetailSerializer.content" } },
  "quota": { "tokens_used": 3060, "generations_used": 2, "can_generate": true }
}
```
`program.content` is produced by the existing `ProgramService(unsaved_program).compute_preview()`, so the frontend reuses `ProgramSessionsTimeline` unchanged.

Errors: 400 validation · 400 `PROMPT_TOO_LARGE` · 422 `NOT_ENOUGH_EXERCISES` · 422 `AI_INVALID_OUTPUT` · 429 `THROTTLED` / `GLOBAL_DAILY_CAP_REACHED` / `USER_QUOTA_EXCEEDED` · 502 `AI_OUTPUT_TRUNCATED` / `AI_PROVIDER_ERROR` · 503 `AI_DISABLED`.

### `POST /api/ai/save-program/`
Auth. No LLM call and no throttle; it is idempotent per draft.

Request: `{ "draft_id": "uuid", "name": "optional override ≤ 200 chars" }`.

Steps, in one transaction with `select_for_update` on the draft:
1. Create a `Program` with `is_public=False`, `owner=user`, `source="ai"`, and `slug = "ai_" + uuid4().hex[:12]`. The slug is set explicitly because the validator derives the slug from the EN name, and a blank unique slug would collide.
2. Translated fields (`name`, `description`, `realistic_if`, `not_realistic_if`) are written for the request language **and** copied to `en` when that language isn't `en`. This keeps parler's `fallbacks: ["en"]` resolvable.
3. `save()` re-runs `ProgramDataValidator`.
4. Set `draft.saved_program`.

Responses: 201 `{ "program_id": "uuid" }` · 404 unknown or other user's draft · 409 `DRAFT_ALREADY_SAVED` (body includes the existing `program_id`) · 410 `DRAFT_EXPIRED`.

URLs: `apps/ai_coach/urls.py` mounted with `path("api/ai/", include("apps.ai_coach.urls"))` in `core/urls.py`.

---

## 7. Frontend — AI Coach page

Follows the existing conventions in `CLAUDE.md` §5.

**Route & data**
- `app/[locale]/(app)/ai-coach/page.tsx`: server component wrapped in `protectedPage`.
- It fetches `/ai/quota/`, `/programs/filters/` (level/focus labels) through `fetchFromServer`, then renders the client component.

**Components** (`features/ai-coach/components/`)
- `AiCoachClient.tsx` (`"use client"`): state machine `form → generating → preview → saved`.
- `AiQuotaCard.tsx`: `Card` showing generations left, a token bar and `resets_at` (formatted with `date-fns` as in `components/ui/date.tsx`). It disables generation when `can_generate` is false and shows the translated `blocking_reason`.
- `AiGenerateForm.tsx`: `react-hook-form` with `select` for goal/level, number selects for sessions/cycles, `input` for notes (maxLength 200), and a `Button` with a loading state (a generation can take 10–20 s).
- `AiWorkoutPreview.tsx`: reuses `ProgramRealisticSection` and `ProgramSessionsTimeline` from `features/programs/components/detail/`, plus `Tag` for focus axes. It has **Save** and **Regenerate** buttons; Regenerate is disabled when the quota is exhausted.
- Layout uses `Stack size="xl"` and `Container` through the `(app)` layout.
- Styling uses semantic tokens only (`bg-card`, `text-muted-foreground`, `bg-primary`), with dark mode via the existing `.dark` variables.

**Calls**
- `fetchFromClient("/ai/generate-program/", locale, "POST", body)` and `fetchFromClient("/ai/save-program/", …)`.
- On save success: `toast.success`, then `router.push("/programs/{id}")` from `@/i18n/navigation`.
- On error: `toast.error((e as Error).message, { position: "bottom-center" })`, as in every existing component. `detail` is already translated by the backend, so the frontend never maps error codes.
- On `e instanceof ApiError && e.status === 429` (L1, L2 or L3): re-fetch `GET /ai/quota/` and let `can_generate` / `blocking_reason` drive the disabled state. The three 429 cases don't need to be told apart client-side.
- After each generation, the quota is refreshed from the response's `quota` field.

**Saved programs**
- `ProgramCard` and `ProgramHeader` show a `Tag` "AI" when `source === "ai"`.
- Enrolling uses the existing `ProgramHistorySection` flow; nothing new is needed.

**i18n**
- New namespace `AiCoachPage` (title, form labels, goal help, preview, save/regenerate, disclaimer, and one label per `blocking_reason` for the quota card) and the key `Header.ai_coach`. No `errors.*` keys: error messages come translated from the backend (project convention).
- Keys go in **en, fr and es**. The spec targets `/en` and `/fr`, but routing serves `/es` as well and a missing key breaks that locale.
- Backend `detail` strings use `gettext_lazy`, with `.po` entries for fr and es (`makemessages` / `compilemessages`).

**Disclaimer**
- The page shows the README disclaimer: generated workouts are not professional advice.

**Types**
- Run `yarn generate:types` after the backend lands, then add `types/api/ai/index.ts` aliases (`AiQuotaType`, `AiGenerateRequestType`, `AiGenerateResponseType`).

---

## 8. Configuration

New settings read from env in `core/settings.py`, also added to `.env.example`, `.env.prod.example` and the CI test env (with an empty key):

| Variable | Default | Purpose |
|---|---|---|
| `OPENAI_API_KEY` | `""` | empty → AI disabled (503) |
| `AI_MODEL_NAME` | `gpt-5.4-mini` | model id |
| `AI_REASONING_EFFORT` | `low` (empty → not sent) | keeps reasoning inside the output cap |
| `AI_REQUEST_TIMEOUT_S` | `30` | under gunicorn `--timeout 120` |
| `AI_GLOBAL_DAILY_TOKEN_LIMIT` | `50000` | L2 |
| `AI_USER_DAILY_TOKEN_LIMIT` | `5000` | L3 |
| `AI_USER_DAILY_MAX_GENERATIONS` | `3` | L3 |
| `AI_MAX_PROMPT_TOKENS` | `1500` | L4 |
| `AI_MAX_OUTPUT_TOKENS` | `1200` | L4 |
| `AI_MAX_CATALOG_EXERCISES` / `AI_MIN_CATALOG_EXERCISES` | `25` / `4` | grounding |
| `AI_PRICE_INPUT_PER_1M_USD` / `AI_PRICE_OUTPUT_PER_1M_USD` | empty (optional) | Spend tracking only (`estimated_cost_usd`); no limit uses them. Unset → cost recorded as 0. **Decided:** the OpenAI account runs on prepaid credit without auto-recharge, so spend is already hard-capped by OpenAI. See `backend/apps/ai_coach/README.md`. |
| `AI_DRAFT_TTL_HOURS` | `24` | draft expiry |
| `AI_CREDIT_EXHAUSTED_COOLDOWN_MINUTES` | `30` | how long the app stays disabled after OpenAI reports `insufficient_quota` before trying again (4.4) |

New dependencies: `openai`, `tiktoken` (pinned).

---

## 9. Tests (`apps/ai_coach/tests/`, `APITestCase` + factory_boy)

The OpenAI client is always mocked at `apps/ai_coach/llm.py`; CI never calls the API.

- **Auth**: 401 on all 3 endpoints without a token. Another user's `draft_id` → 404. Another user's AI program → 404 on `/programs/{id}/` and rejected on enrollment (P3/P4).
- **L1**: 6th request in a minute → 429 `THROTTLED`; 11th in an hour → 429 (use `override_settings` on the throttle rates and clear the cache in `setUp`).
- **L2**: seed logs totalling 49,000 tokens across users → 429 `GLOBAL_DAILY_CAP_REACHED`. A row older than 24h is ignored. A user-deleted row (`user=NULL`) still counts.
- **L3**: 3 counted generations → 429 `USER_QUOTA_EXCEEDED`. Tokens ≥ 5000 → 429. `provider_error` and `rejected` rows are not counted as generations.
- **L4**: catalog or notes pushing the prompt above 1500 → 400 `PROMPT_TOO_LARGE` and the mock is not called. Assert the mock received `max_output_tokens=1200`.
- **Grounding**: the pre-filter respects goal and level. An unknown key or an id missing from the DB → 422 `AI_INVALID_OUTPUT`, with tokens logged. Bad `value` bounds or ungrouped climbing → 422.
- **Outcomes**: truncated → 502 with status `truncated`; provider exception → 502 with `provider_error`; empty key → 503.
- **Credit exhausted**: mocked `RateLimitError(code="insufficient_quota")` → 503 `AI_DISABLED` and a `provider_error` row with `INSUFFICIENT_QUOTA` and 0 tokens. During the cooldown, the next request is 503 with no provider call and no new row, and `GET /quota/` shows `AI_DISABLED` for every user. After the cooldown (row aged past it), the provider is called again. Exactly one admin email per cooldown. An OpenAI `rate_limit_exceeded` stays 502 and doesn't disable the app.
- **Usage log**: real usage replaces the reservation; cost uses the configured prices.
- **Save**: creates a private program with `owner`, `source=ai`, `ai_` slug, a valid `content` and both translations. Second save → 409. Expired draft → 410.
- **Quota endpoint**: counts and `resets_at` are correct, and the call creates no log row.
- **Frontend**: `yarn lint` and `yarn typecheck` (CI only runs lint today; consider adding typecheck).

---

## 10. Implementation plan (one PR per step, backend first)

1. **Prerequisites**: P1–P5 (migrations, fixture backfill, queryset fixes, DatabaseCache), with tests for P3/P4.
2. **`apps/ai_coach` core**: models + migration, settings, `quota.py` (L2/L3 + reservation), `throttles.py`, `prompt.py` (grounding + tiktoken L4), `schemas.py`, `llm.py`, `services.py`. Unit tests.
3. **Endpoints**: serializers, views, URLs, error envelope, OpenAPI enums. API tests.
4. **Frontend**: types, page, components, header link, i18n in en/fr/es, AI tag on program cards.
5. **Ops**: env examples, Dockerfile tiktoken warm-up, `seed_demo_data` cleanup of demo AI programs, README/ARCHITECTURE note ("4-layer cost guardrails").

---

## 11. Open decisions

- **D1 — Demo accounts. Decided:** generation allowed, 50 generations / 24h per demo account, with separate token limits and a separate global pool (100,000 tokens per account and for the 3 accounts together, configurable) so demo usage never blocks real users. Their AI programs are purged by the full `seed_demo_data` run only (the nightly `--tracking-only` run keeps them).
- **D2 — Exercise metadata.** Appendix A is applied in `exercises.json`, still open for review. Every goal × level combination currently has at least 4 exercises; a test (`apps/programs/tests/test_exercise_metadata.py`) fails if an edit drops one below that minimum.
- **D3 — AI programs in `GET /programs/`.** Proposal: shown to their owner with an "AI" tag. The alternative is detail-only access, through the dashboard and history.
- **D4 — Model & pricing.** Before implementation, check that `gpt-5.4-mini` is available on the account, what reasoning-effort values it accepts, and its current per-token prices.

---

## Appendix A — exercise metadata backfill (applied in `exercises.json`; review open, D2)

GF = `general_fitness`, CP = `climbing_performance`; B/I/A = beginner/intermediate/advanced.

| Exercise | goals | levels |
|---|---|---|
| Push-Up, Squat, Plank, Mobility | GF, CP | B, I, A |
| Mountain Climber | GF | B, I, A |
| Glute Bridge | GF, CP | B, I |
| Hollow Body, Pull-Up | GF, CP | I, A |
| Lock-Off, Easy Hangboard | CP | I, A |
| Easy Traverse, Basic Boulder | CP | B, I |
| Technical Boulder, Dyno, Mantle, Heel Hook, Long Circuit | CP | I, A |
| Limit Boulder, Project Boulder, Power-Endurance Circuit | CP | A |
