# v2: the AI Coach

How the AI Coach was designed and built: the need, the key decisions and their trade-offs.
For the project itself, see the [README](../README.md). Full specification:
[`v2-ai-coach-spec.md`](v2-ai-coach-spec.md).

## The need

v1 offers a fixed catalog of hand-written programs. v2 lets a logged-in user describe a goal, a
level, sessions per week, a duration and constraints, and get a **tailor-made program** they can
save and follow like any catalog program.

Constraints set from the start:

- **No invented exercises**: only exercises that exist in the database.
- **Controlled cost**: the OpenAI account runs on prepaid credit, shared by every user.
- **Reuse what exists**: the result must be a normal `Program`, so enrollment and tracking work unchanged.
- **Privacy**: no personal data in prompts; prompts and completions are never logged.

## The core idea: the AI is a new producer of programs

NextStep stores a program as a JSON blueprint (`Program.content`: sessions → sequences →
exercises, repeated over cycles with progression), validated by `ProgramDataValidator`.
So the AI only has to produce a **valid blueprint**. Display, enrollment, session tracking and
history needed no change.

## Architecture

![v2 components](diagrams/ai-coach/components.png)

- A new Django app, `apps.ai_coach`, with one responsibility per module. `llm.py` is the only
  module that imports the OpenAI SDK, so tests mock a single client and never call the API.
- Three endpoints, authenticated only: `GET /api/ai/quota/`, `POST /api/ai/generate-program/`,
  `POST /api/ai/save-program/`. Errors share one shape, `{code, detail}`: a stable code for the
  frontend and a server-translated message.
- **Synchronous call** (30 s timeout, one retry) rather than Celery + Redis, which would add two
  services to a low-traffic app. gunicorn runs threaded workers so a slow generation doesn't
  block the API.

![v2 data model](diagrams/ai-coach/data.png)

- **Prerequisites fixed first**: exercises gained `goals` and `levels` (Postgres arrays with GIN
  indexes) for SQL pre-filtering; programs gained `owner` and `source`; every program query goes
  through `Program.objects.visible_to(user)` (public or owned), so a private AI program never
  leaks to other users.
- `AIUsageLog`: one row per attempt, the **single source of truth for quotas** (no Redis).
- `AIProgramDraft`: the generated program is kept server-side for 24 h; saving only takes its
  id, so the client can't inject content and a double click returns 409 instead of a duplicate.

## Generation: making hallucination impossible

![Generation and save sequence](diagrams/ai-coach/generation.png)

1. **SQL grounding**: only exercises matching the goal **and** the level are offered (≤ 25).
   With fewer than 4, the request is refused before any call.
2. **Short keys**: the model sees `E01…E25`, never UUIDs. A UUID costs ~25 tokens; 36 of them
   would eat most of the 1,200-token output cap.
3. **Strict structured output**: the JSON schema is built per request, with `exercise_id` as an
   enum of that request's keys. OpenAI's strict decoding cannot produce anything else.
4. **Defense in depth**: after the call, every key is checked, every exercise is re-read from the
   database, bounds are enforced (including the last cycle after progression), then the
   existing `ProgramDataValidator` runs. Slugs and exercise data always come from the database.

Two details worth noting:

- `responses.create` is used instead of `responses.parse`. `parse()` validates inside the SDK and
  raises on a truncated answer *before* the usage can be read, so billed tokens would go
  unrecorded.
- **Prompt injection**: the free-text notes are sanitized, fenced and labelled as data. At worst,
  an injection yields a mediocre but **valid** program, because the output is schema-constrained.

## Cost control: 4 guardrails

![Cost guardrails](diagrams/ai-coach/guardrails.png)

| Layer | Default rule |
|---|---|
| L1: DRF throttling | 5/min and 10/hour per user |
| L2: global circuit breaker | 50k tokens per rolling 24 h for the whole app |
| L3: per-user quota | 5k tokens and 3 generations per rolling 24 h |
| L4: token caps | prompt ≤ 1,500 (tiktoken, before the call), output ≤ 1,200 |

- **Rolling 24 h** windows, not a midnight reset that would let a user double up.
- **Reserve, then settle**: under a Postgres advisory lock, a `pending` row reserves the
  worst case (prompt + 1,200 output) before the call, then gets the real usage. Concurrent
  requests see each other's reservations, so the global cap is never exceeded.
- **Credit exhausted**: OpenAI's `insufficient_quota` switches the coach off for everyone for
  30 minutes (derived from `AIUsageLog`, no extra state), sends one alert to the admin, then
  retries by itself. It is the feature's only email: users never receive any.
- **Demo accounts**, shared by portfolio visitors, have their own limits (50 generations per
  day) and their own global pool, so they can never block real users.
- A typical generation costs about 1,700 tokens.

## Frontend

- `/ai-coach` page protected with the same `protectedPage` guard as the program pages.
- Live quota card (generations left, token bar, reset time), refreshed every 60 s, when the tab
  regains focus and after each generation.
- Form with an explicit loading state, an error message and hint per error code (429 shows when
  the quota comes back), a preview that reuses the program detail components, a token badge,
  and save with redirect to the new program.
- A disclaimer: generated programs are suggestions, not professional advice.
- "AI" tag on generated programs, in the list and on the detail page; translated in English, French and Spanish.

## Testing

- **165 backend tests** for the AI app, all with a mocked OpenAI client: quotas and concurrency,
  invalid model output, truncation, provider errors, credit exhaustion, demo accounts, API
  contract, and a check that no email ever reaches a user.
- A **mutation check**: removing the key check, the database re-read or the bounds makes tests
  fail.
- Frontend typecheck, lint and production build in CI.
- One real end-to-end run: generation (1,716 tokens), save, duplicate save refused, program page.

## Trade-offs

| Chosen | Rejected | Why |
|---|---|---|
| Existing `Program.content` | New AI program model | Everything downstream works unchanged |
| Short keys + strict enum | UUIDs or slugs sent to the model | Token cost; invented ids become impossible |
| SQL filter on goals / levels | Embeddings, vector search | Small, well-labelled catalog |
| Quotas summed from `AIUsageLog` | Redis counters | No new service, auditable |
| Server-side draft + id | Client sends the program back | Integrity and idempotency |
| Synchronous call | Celery + Redis | Simplicity at low traffic |

## Limits and next steps

- Generated programs can't be edited; you generate a new one.
- Generation takes 5 to 20 s. At higher traffic: background job with streaming or polling.
- Exercise metadata (`goals`, `levels`) is hand-labelled; its quality drives program quality.
- No cost dashboard yet (Prometheus metrics would be the next step), and no browser end-to-end test.
