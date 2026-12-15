# CLAUDE.md — NextStep

Fitness progression app: Django REST API (`backend/`) + Next.js App Router (`frontend/`), run with Docker Compose. The core design idea is that **programs are JSON blueprints** (`Program.content`) and **user progress is minimal relational state** (`tracking` app). See `README.md` and `ARCHITECTURE.md` for the reasoning behind it.

## 1. Layout & architecture

```
NextStep/                     # parent repo: infra, CI, docs
├── backend/                  # git SUBMODULE (NextStep_BE): Django 5.2 + DRF, Python 3.14
│   ├── core/                 # settings.py, urls.py (all apps mounted under /api/)
│   ├── apps/users/           # custom User, auth views (JWT cookies), IsNotDemoUser
│   ├── apps/programs/        # Exercise, Program (+ services/program_validator.py, fixtures/, mgmt commands)
│   ├── apps/tracking/        # UserProgram, UserProgramSession, UserProgramFeedback, CurrentUserOnlyMixin
│   ├── apps/utils/           # abstract base models, auth/permission classes, Accept-Language middleware, PrivacyPolicy
│   ├── specs/                # PlantUML diagrams (database.puml, sequence.puml, …)
│   └── entrypoint.sh         # wait for DB → migrate → upsert fixtures → seed demo → compilemessages → run
├── frontend/                 # git SUBMODULE (NextStep_FE): Next 16, React 19, TS, Tailwind v4, next-intl
│   ├── app/[locale]/         # all routes are locale-prefixed; (app)/ group = Header/Footer layout
│   ├── features/<domain>/    # feature components (dashboard, programs, training, profile)
│   ├── components/ui/        # shadcn/ui primitives (new-york style)
│   ├── components/{auth,layout}/
│   ├── lib/api/              # fetchFromServer (RSC) / fetchFromClient (browser) / core.ts
│   ├── lib/auth/             # protectedPage HOC (server), AuthProvider + useAuth (client)
│   ├── i18n/ + messages/     # next-intl routing + en/es/fr JSON
│   ├── types/api/            # generated.ts (OpenAPI) + hand-written per-domain types
│   └── proxy.ts              # next-intl middleware (Next 16 "proxy" file)
├── docker-compose.yml        # dev: django, nextjs, postgres:18, pgadmin, mailhog, plantuml
├── docker-compose.prod*.yml, Caddyfile.local, scripts/
└── .github/workflows/deploy.yml
```

- Submodules: commits inside `backend/` or `frontend/` happen in those repos; the parent repo only records the submodule pointer.
- API docs: `/api/docs/` (Swagger, drf-spectacular), schema at `/api/schema/`. Health: `/api/health/`.
- Prod: Caddy → Next.js :3000 and Django :8000 (gunicorn) on one Hetzner VPS; `/admin/*` is blocked at the proxy.

## 2. Data model

All models inherit `AbstractBaseUUID` (UUID `id` pk) and `AbstractTimeStamped` (`created_at`, `updated_at`) from `apps/utils/models.py`. Translatable fields use **django-parler** (`TranslatedFields`, langs en/fr/es, fallback en).

**users**
- `User` (`AUTH_USER_MODEL = "users.User"`): `email` (unique, USERNAME_FIELD), `first_name`, `last_name`, `is_active`, `is_staff`, `date_joined`, `gdpr_consent`, `gdpr_consent_date`. No username.
- `UserActionToken`: FK `user` (related `action_tokens`), `token` (UUID, unique), `expires_at`, `action` (e.g. RESET_PASSWORD).

**programs**
- `Exercise`: `resolution` (repetition/seconds), `practice_zone`, translated `name`/`description`, `slug` (auto from EN name, `_` separators), `image`, `gif`, `video`.
- `Program`: `focus`, `level`, `focus_axes` (Postgres ArrayField), translated `name`/`description`/`realistic_if`/`not_realistic_if`, `slug`, `duration_days`, `is_public`, `content` (JSON blueprint: cycles → sessions → sequences of `{exercise: <slug>, value}`), `cycle_rhythm` (JSON). `save()` runs `ProgramDataValidator`.
- Exercises are referenced **by slug inside `Program.content`**, not by FK.

**Workout = the training plan built from `Program.content`** (keep this name; there is no `Workout` model)
- Stored blueprint, validated by Pydantic `ProgramContent` (`apps/programs/schemas.py`):
  `{version, sessions: [{session, focus, zone?, sequences: [[{exercise: <slug>, value, practice_zone?}]]}], repeat: {cycles, progression: {<slug>: {increment, per_cycle}}}}`.
  A *sequence* is a group of exercises done together; a *session* is a list of sequences; the sessions form one *cycle*, which is repeated `repeat.cycles` times.
- `ProgramDataValidator` (on `save()`): parses the schema, checks every slug exists in `Exercise`, keeps `climbing_gym` items grouped within a session, validates `focus_axes`, and sets `duration_days = len(sessions) × cycles`.
- Expansion: `ProgramService.compute_preview()` (`apps/programs/services/program_services.py`) unrolls the blueprint into `{sessions_per_cycles, total_cycles, total_sessions, cycles: [{cycle, sessions: [{session, sequences}]}]}`. Each item's `value` is `base + (cycle-1) × increment × per_cycle`, and the item is enriched with the exercise's translated name/description/resolution/practice_zone. This expanded form is what `ProgramDetailSerializer.content` returns.
- Frontend: `features/training/services` picks today's sequences from `content.cycles` using `UserProgram.next_cycle` / `next_session_in_cycle`. When a session is logged, its sequences are stored as `UserProgramSession.session_snapshot`.
- `cycle_rhythm` (e.g. `{total_sessions, strength, conditioning, off_or_active}`) is descriptive metadata and isn't used to build the workout.

**tracking** (user progress through a workout)
- `UserProgram`: FK `user` (`user_programs`), FK `program` (`user_programs`), `status` (active/completed/abandoned). DB constraint: at most one `active` per user.
- `UserProgramSession`: FK `user_program` (`sessions`), `cycle_count`, `session_in_cycle`, `session_snapshot` (JSON copy of the session), `rating` (null = not done; `completed` property). Unique on (user_program, cycle_count, session_in_cycle).
- `UserProgramFeedback`: FK `user_program` (`feedbacks`), `usefulness`, `would_repeat`, `comment`.

Choices live in each app's `choices.py`; enum names are pinned in `SPECTACULAR_SETTINGS` so generated TS types stay stable.

## 3. Auth & permissions

**Backend (DRF + SimpleJWT)**
- Defaults (`core/settings.py`): auth `apps.utils.authentication.JWTAuthenticationExcludeOptions`, permission `apps.utils.permissions.IsAuthenticatedExcludeOptions` → **every endpoint requires auth unless it opts out**; OPTIONS preflight is always let through.
- Tokens: access 10 min, refresh 2 days, rotated. `POST /api/token/` (`CookieTokenView`) sets cookies `_at` (access, **not** HttpOnly so SSR can read it) and `_rt` (refresh, HttpOnly) unless header `X-Client-Type: mobile`. `POST /api/token/refresh/` reads `_rt` from the cookie. `POST /api/logout/` deletes both.
- Cookies: `secure = not DEBUG`, SameSite `Lax` in dev / `None` in prod; `CORS_ALLOW_CREDENTIALS = True`.
- Patterns used:
  - `ProgramViewSet.get_permissions()`: SAFE_METHODS → `IsAuthenticated`, writes → `IsAdminUser`; queryset limited to `is_public=True`. **This is what restricts program list/detail (`GET /api/programs/`, `/api/programs/{id}/`) to authenticated users.**
  - `ExerciseViewSet`: `IsAdminUser` only. `*/filters/` views, `users/create/`, `privacy/`: `AllowAny`.
  - `CurrentUserOnlyMixin` (`apps/tracking/mixins.py`): filters querysets by `user_field` (e.g. `user__id`, `user_program__user_id`) and raises `PermissionDenied` when a `user_program_id` URL kwarg isn't the caller's. Use it for any user-owned resource.
  - `IsNotDemoUser` (`apps/users/permissions.py`): blocks `demo1..3@nextstep.com` on sensitive writes (password change/reset, session delete, account delete). Add it to new destructive endpoints.

**Frontend (Next.js)**
- Server pages: wrap the default export with `protectedPage(Page)` (`lib/auth/server.tsx`). It calls `GET /users/current/` via `fetchFromServer`; if that fails it redirects to `/{locale}/?showAuthDialog=true`, where `OpenAuthDialogFromQuery` opens the login dialog. Used by: `programs`, `programs/[id]`, `dashboard`, `profile`, `training`.
- `fetchFromServer` forwards all cookies + `Authorization: Bearer <_at>` and `Accept-Language`; on 401 it calls `/token/refresh/` once and retries.
- Client: `AuthProvider`/`useAuth()` (`lib/auth/authProvider.tsx`) holds `user`, `login`, `logout`, `openAuth`. `fetchFromClient` keeps the access token in memory and refreshes on 401. `ProtectedLink` / `ProtectedButton` open the auth dialog instead of navigating when logged out.
- There is no Next.js middleware auth guard; `proxy.ts` only handles locale routing. Real enforcement is the DRF permission; `protectedPage` is the UX layer. Keep both in place.

## 4. Commands

Dev stack (from repo root, needs `.env` copied from `.env.example`):
```bash
git submodule update --init --recursive
docker compose up --build              # FE :3000, API :8000, pgAdmin :8888, Mailhog :8025
```
The django container's entrypoint runs `migrate`, upserts fixtures, seeds demo users, and runs `compilemessages` on every start.

Backend (in the container):
```bash
docker compose exec django python manage.py makemigrations
docker compose exec django python manage.py migrate
docker compose exec django python manage.py test --verbosity=2        # all tests (same command as CI)
docker compose exec django python manage.py test apps.tracking        # one app
docker compose exec django python manage.py makemessages -l fr -l es && \
  docker compose exec django python manage.py compilemessages
docker compose exec django python manage.py upsert_programs apps/programs/fixtures/fitness_programs.json
docker compose exec django python manage.py seed_demo_data [--tracking-only]
```
Tests use `APITestCase` + factory_boy (`apps/*/tests/factories.py`) against Postgres (ArrayField/JSONB means SQLite won't work). Outside Docker you must export the env vars listed in `deploy.yml` job `test-backend`.

Frontend (in the container, or `cd frontend` with Node ≥ 20.19 / CI uses 24):
```bash
docker compose exec nextjs yarn lint          # CI gate (eslint, next core-web-vitals + TS)
docker compose exec nextjs yarn typecheck     # tsc --noEmit
docker compose exec nextjs yarn build         # prod build (output: standalone)
docker compose exec nextjs yarn generate:types   # regenerate types/api/generated.ts from http://django:8000/api/schema/
```
Use yarn (`yarn.lock`). Regenerate API types after changing serializers or choices.

CI (`.github/workflows/deploy.yml`) runs **only on `v*` tags**: Django tests (Python 3.14, Postgres 18) + frontend lint → build/push images to ghcr.io → SSH deploy to the VPS.

## 5. UI, i18n & security conventions

**UI**
- Tailwind v4 (`@import "tailwindcss"` in `app/globals.css`), theme via OKLCH CSS variables (`--primary`, `--card`, …) with a `.dark` variant (`next-themes`, `ThemeToggle`). Use the semantic tokens (`bg-primary`, `text-muted-foreground`), not raw colors.
- shadcn/ui primitives in `components/ui/` (Radix + `cva` + `cn()` from `@/lib/utils`). Icons: `lucide-react`. Toasts: `sonner` (`toast.error(..., { position: "bottom-center" })`). Forms: `react-hook-form`.
- Layout helpers: `Container`, `Stack size="xl"` in `components/layout/`.
- Pages are thin server components that fetch with `fetchFromServer` and pass data to `features/<domain>/components/*`; interactive parts are `"use client"` components (e.g. `TrainingPageClient`, `ProgramListClient`).
- Imports use the `@/` alias.

**i18n**
- Locales `en` (default), `fr`, `es`; every route lives under `app/[locale]/` (`/en/...`, `/fr/...`, `/es/...`).
- Use `Link`, `redirect`, `useRouter`, `usePathname` from `@/i18n/navigation`, not from `next/*`, so the locale prefix is kept.
- UI strings: `messages/{en,fr,es}.json`, namespaced by component/page (`HomePage`, `Header`, `DashboardPage`…); `getTranslations("NS")` in server components, `useTranslations("NS")` in client. Add every key to **all three** files.
- Backend content (program/exercise names, choice labels, errors) is translated server-side: the FE sends `Accept-Language`, `AcceptLanguageHeaderMiddleware` activates it, parler/gettext pick the language. Backend strings use `gettext_lazy as _` with `.po` files in `apps/*/locale/`.

**Security**
- Secrets only in `.env*` (gitignored, except the `*.example` files). Never commit or print `.env`, `.env.prod`, `.env.prod.local`.
- Default-deny DRF permissions; scope user data with `CurrentUserOnlyMixin`; mark staff-only writes with `IsAdminUser`; add `IsNotDemoUser` to destructive or account endpoints.
- Restrict HTTP verbs explicitly (`http_method_names`, explicit mixins) rather than exposing full `ModelViewSet` CRUD.
- Prod: `DEBUG=False` via env, secure cookies, `SECURE_PROXY_SSL_HEADER`, CORS/CSRF origins from env, containers use `expose` not `ports`, Postgres has no public port.
- `Program.content` must pass `ProgramDataValidator`; don't bypass `save()` with raw `update()` on content.
