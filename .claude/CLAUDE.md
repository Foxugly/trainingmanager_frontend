# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Common commands

- `npm start` — dev server on http://localhost:4200 (no proxy; calls `environment.apiBase` directly).
- `npm run build` — production build into `dist/`. Initial-bundle budget set to `1MB` warning / `1.5MB` error in `angular.json` (Angular 22 + Optimus UI 2 + Transloco footprint; check the build output for the current size).
- `npm run watch` — incremental dev build.
- `npm test` — Vitest via `@angular/build:unit-test`. Filter a single spec: `npm test -- --include "src/app/core/auth/auth.service.spec.ts"` (the bare path is interpreted as a project name by `ng test` and fails).
- `npm run api:gen` — regenerates the typed client in `src/app/api/` from `openapi/Training_Manager_API.yaml` (config in `openapitools.json`).

Backend runs separately at `http://localhost:8000` (set in `src/environments/environment.ts`). Spec is still in flux — re-fetch + regen after backend changes.

## Stack

- Angular 22.3 (TypeScript 6.0 strict)
- Optimus UI 2 (`@openng/optimus-ui`, MIT community fork of PrimeNG 21: same components, `p-*` selectors and Aura
  preset, dark mode via `.dark-mode` on `<html>`; `pi pi-*` icons from `@openng/icons`). **PrimeNG ≥ 22 is banned in
  the fleet** (commercial licence) — see foxugly-ops `STANDARD-frontend-layout.md` « Bibliothèque UI ».
- SCSS (BEM + design tokens in `src/styles/`) — Tailwind was removed, do not reintroduce utility classes
- Transloco 8 (5 langs: fr default, nl/en/it/es)
- Vitest 5
- openapi-generator-cli (generator 7.21.0 pinned in `openapitools.json`, typescript-angular, `stringEnums=true`)

## Architecture

All providers live in `src/app/app.config.ts`; routes in `src/app/app.routes.ts`. Standalone components only — don't set `standalone: true` (default since v20).

### Layout shells (3, nested routes)

- **PublicLayoutComponent** — public-facing pages, no auth required:
  `/`, `/home`, `/features`, `/contribute`, `/login`, `/register`,
  `/check-your-email`, `/auth/confirm-email/:key`, `/forgot-password`,
  `/forgot-password/sent`, `/auth/reset-password/:key`,
  `/invitation/:token`. Hosts the public marketing nav + UserMenu when
  authenticated.
- **MainLayoutComponent** — authenticated app shell (`canActivate: [authGuard]`):
  `/dashboard`, `/profile`, `/profile/password` (change-password is a **dedicated
  page**, not a dialog), `/messages`, `/events`, `/programs`, `/teams`,
  `/teams/discover`, `/team-join-requests/magic-action/:token`.
- **AdminLayoutComponent** — nested inside MainLayout under `/console` with
  `[authGuard, superuserGuard]` (`core/auth/superuser.guard.ts`); taxonomy CRUD (sports, energy-systems, energy-segments, modalities). The admin entry in the topmenu is gated the same way (`isSuperuser` computed off `Me.is_superuser`) — superuser, **not** plain staff.

### Per-feature convention

`src/app/features/{feature}/` with the trio `{feature}-list`, `{feature}-form`, `{feature}-detail`. Some features add `-discover`, `magic-action`, dialogs (e.g. `generate-events-dialog`, `regenerate-training-dialog`, `round-form-dialog`, `exercise-form-dialog`), or in-tab managers (e.g. `attendance-manager` embedded inside the events-detail attendance tab — there is no standalone attendance route). All routes are lazy-loaded via `loadComponent` / `loadChildren`.

**`teams-form`, `teams-detail` and `events-detail` are thin parents** that delegate to extracted child components (the big detail/form pages were decomposed): teams-form hosts `app-team-slots-editor`, `app-team-managers`, `app-team-place-pool` (the sport tab itself is inline — a `sport_ids` multiselect + `default_sport_id` select); teams-detail hosts `app-team-requests` (the manager join-requests + invitations tab, emits `(countChange)` for the tab badge + `(membershipsChanged)` after an accept) alongside `app-team-discussions`/`app-team-stats`; events-detail hosts `app-event-roti`, `app-event-rsvp`, `app-event-training` (rounds + exercises editor), plus the already-extracted `app-attendance-manager` / `app-attachment-list`. **Child↔parent contracts** (stateless-picker style): `app-team-place-pool` emits `(placeIdsChange)`/`(defaultPlaceIdChange)`/`(poolChange)` (the parent keeps the form controls + feeds the pool to the slots editor); `app-event-training` takes `event`/`team`/`canManage`/`restrictedViewer` and emits `(stateChange)`=`{totalDistance,loading}` (the parent owns the header total + the `event.total` auto-patch) and `(reloadRequested)` after a mutation (the parent refetches the event and feeds a fresh one back down). The training editor builds its rounds+exercises from the event's embedded **`rounds_detail`** (one request on retrieve) — no per-round/per-exercise fetch.

**Multi-sport teams:** a team practises several sports (`team.sports`, each `TeamSportRead` with `is_default`); write via `sport_ids` + `default_sport_id`. `team.sport` (read) is the default. Per-session sport lives on `event.sport`, per-slot on the slot's sport. The session-sport select (events-form), the per-slot sport column (slots editor) and the event-detail sport badge only show when the team has >1 sport. The events-detail catalog pickers scope to `event.sport`. Backend design: `trainingmanager_server/docs/multi-sport-teams-design.md`.

### Shared UI (`src/app/shared/ui/`)

- **TopmenuComponent** (`src/app/core/layout/topmenu/`) — sticky top bar (`position: sticky` on `:host`), `mode = input<'public'|'authenticated'>()`, embeds `app-language-switcher` + `app-user-menu`. Hamburger drawer ≤ 960 px via CSS media query. Owns `mobileMenuOpen` signal; closes on `NavigationEnd`, click-outside, Escape. `aria-controls` linkage + focus trap + focus restoration in the drawer.
- **FooterComponent** (`src/app/core/layout/footer/`) — single-line ~35 px footer used only by `PublicLayoutComponent`. Renders `app.title · app.tagline · Version X.Y.Z · author · ©year`.
- **DetailHeaderComponent** — single-line toolbar header
  `[← back] [icon + eyebrow + title + suffix + badges centered] [icon-only actions]`
  with 5 ng-content slots: `banner / titleSuffix / badges / actions / meta`
  + an optional `subtitle` slot for short descriptive text below the title.
  Sticky condensed bar at scroll, driven by an IntersectionObserver on a
  zero-height sentinel div. Used on teams/programs/events detail.
- **EmptyStateComponent** — icon-pill + title + subtitle + ng-content
  CTAs. 4 tones (indigo/emerald/rose/gray). Used on every list +
  dashboard empty section.
- **UserMenuComponent** — auth-aware menu (avatar + lang switcher +
  logout) reused in both PublicLayout and MainLayout headers.

### Auth flow

**Refresh token in an HttpOnly cookie, access token in memory** (fleet design piloted on PushIT, `OPERATIONS.md §3.25`; backend side in trainingmanager_server `CLAUDE.md` › "Refresh token transport"). The auth calls (login `auth/token/`, `auth/token/refresh/`, `auth/logout/`, magic-link exchange, email confirm, password reset confirm, password change, account delete, invitation completion) carry the `COOKIE_AUTH` HttpContext flag (`cookieAuthContext()` in `core/auth/auth-context.ts`); `authInterceptor` turns it into `X-Auth-Mode: cookie` + `withCredentials`. The backend then sets / rotates / clears the `tm_refresh` cookie (`HttpOnly; Secure; SameSite=Lax; Path=/api/v1/auth/` on tm-api) and leaves `refresh` out of the body. Every other API call stays plain Bearer, without credentials. The KMP app keeps body tokens (no header).

`AuthService` (`src/app/core/auth/auth.service.ts`) holds the current `Me` as a signal; `TokenStorage` holds the access token **in memory** plus the non-secret `tm.session` hint in localStorage. Surfaces:

- `login(email, password, remember = false)` — `remember` picks the refresh lifetime server-side (30 d instead of 7 d), and with it the cookie's Max-Age.
- `startSession(access)` — adopt the access token of any cookie-mode sign-in response (login, magic link, email confirm, password reset, invitation), load `/me/`, set the hint.
- `bootstrap()` runs from `provideAppInitializer` (silent restore): only when the hint (or a legacy token) exists, `POST auth/token/refresh/` (cookie) then `/me/`, capped at 10 s. Anonymous visitors make no call. A 401/403 ends the session; a network error / 5xx keeps the hint (next load retries).
- `refreshMe()` — fire-and-forget /me/ resync after team-quota-affecting mutations.
- `logout()` — best-effort `POST auth/logout/` **without Bearer** (in `AUTH_PATHS`; the cookie authenticates it, so an expired access token cannot 401 it; 5 s timeout, `SKIP_REFRESH_ON_401`), then `clearSession()` = local clear (memory + hint) + `/login`. Account deletion clears the cookie server-side, then `clearSession()`.
- **Migration**: a `tm_refresh_token` left in localStorage by the pre-cookie SPA is presented **once** in the refresh body (cookie mode on, so the rotated token lands in the cookie), then `tm_access_token`/`tm_refresh_token` are deleted (also on 401/403; kept on a network error).
- **Multi-tab**: `refresh()` is shared in-tab and runs under the Web Lock `tm.refresh` across tabs, so two tabs never present the same rotated cookie. `storage` events on `tm.session` carry only "session changed" (new value → the other tabs re-run `bootstrap()` from the shared cookie) or "logged out" (removed → drop the user, `/login`). They never carry a token.

`authInterceptor`:

1. Adds `X-Auth-Mode: cookie` + `withCredentials` on API requests flagged `COOKIE_AUTH`.
2. Skips non-API URLs and `AUTH_PATHS` (token, refresh, logout, register, email confirm/resend, password reset/confirm, magic link). `AuthService` is injected only after that check — the i18n catalog request fires while `AuthService` is being constructed (NG0200 otherwise).
3. Attaches `Authorization: Bearer <access>` on every other API call.
4. On 401 (and a session exists) → `AuthService.refresh()` then retry. Refresh failure: `clearSession()` only on 401/403 or no session left (`isSessionEndingError`); network/5xx errors propagate and keep the session. Errors of the replayed request never end the session.

Sentry: `ErrorHandler` = `Sentry.createErrorHandler()` + `TraceService` (app.config.ts); `core/sentry-scrub.ts` masks URL tokens (confirm/reset/magic-link/invitation/`s/e`/magic-action routes, their API lookups, encoded `returnUrl`, `uid|token|key|code` params) in `beforeSend`/`beforeSendTransaction`/`beforeBreadcrumb`. Release = `tm-frontend@<sha>` when deploy.yml builds with `--define TM_BUILD_SHA=…` (`core/build-info.ts`), else SSM `SENTRY_RELEASE`. Prod builds emit **hidden** source maps (`angular.json`); `deploy.yml` uploads them to Sentry (`@sentry/cli` 4 = the `sentry` CLI, project `tm-frontend` or repo var `SENTRY_PROJECT`) only when the `SENTRY_AUTH_TOKEN` secret exists, then deletes every `.map` before packaging (the vhost also 404s `*.map`).

CI: `ci.yml` job **`Unit tests`** (Vitest + prod build) on every PR — required check, alongside `drift` and `e2e`.

`authGuard` redirects unauthenticated users to `/login?returnUrl=<state.url>`. `LoginComponent` reads `returnUrl` post-success.

### Generated API client (`src/app/api/`)

**Do NOT hand-edit.** Fully overwritten by `npm run api:gen`. Wired via `provideApi(environment.apiBase)` in `app.config.ts`. Import:

```ts
import { EventsService } from '../../api/api/events.service';
import { Event } from '../../api/model/event';
```

#### Codegen gotchas

- Untyped backend responses → `Observable<any>`. Either ask backend to
  add `@extend_schema(responses=…)` (preferred) or declare a local
  interface + `as unknown as Observable<…>` cast as a temporary bridge.
  See historical TokenPair / password-reset cleanups.
- List endpoints take a single typed `*RequestParams` object
  (`useSingleRequestParameter=true`), e.g. `eventsList({ dateGte, referProgram })`.
  Adding a backend filter just adds an optional field — no argument-order shift,
  no call-site breakage.
- Enums are string-valued (`stringEnums=true`): match exact strings.

### i18n

Transloco, `LanguageService` is the single source of truth. `switchLanguage(code)` applies optimistically, persists via `PATCH /me/`, rolls back on failure. An `effect` watches `AuthService.currentUser()` and applies `me.language` at bootstrap/login. `LanguageService` is force-instantiated in `provideAppInitializer` so this effect is wired before `bootstrap()` resolves.

Catalogs in `public/i18n/*.json`. Namespace by `feature.section.key`. New keys ALWAYS go to all 5 languages (CI doesn't enforce — discipline).

**Marketing pages exception**: `/contribute` and `/about` use **TS-factorized i18n** (`contribute-page.text.ts`, `about-page.text.ts`) with `SECTION_DEFS` + per-language `XX_CONTENT` const + `getXxxUiText(lang)` getter that falls back to EN. The component does `protected readonly ui = computed(() => getXxxUiText(this.languageService.activeLang()))`. Use this pattern for complex multi-section "marketing" pages (sections + items); use Transloco JSON elsewhere.

## Code conventions

### TypeScript

- Strict mode is on (`strict`, `noImplicitOverride`, `noPropertyAccessFromIndexSignature`, `noImplicitReturns`, `noFallthroughCasesInSwitch`, `strictTemplates`).
- Prefer type inference. Avoid `any`; use `unknown` when uncertain.

### Angular

- Standalone only.
- Signals: `signal` / `computed` / `set`/`update` — never `mutate`.
- `inject()` — no constructor injection.
- `input()` / `output()` functions — no decorators.
- `ChangeDetectionStrategy.OnPush` on every component.
- No `@HostBinding` / `@HostListener` — use the `host` object.
- Reactive forms over template-driven.
- `NgOptimizedImage` for static assets (not for inline base64).
- External templates/styles paths relative to the component TS file. **Exception:** a handful of tiny presentational atoms in `shared/ui/` (`active-toggle`, `form-footer`, `meta-field`, `page-header`, `status-badge`) intentionally keep an inline `template:` — they are a few lines of markup with no logic, and an external `.html` would add ceremony without benefit. Feature components and anything non-trivial use external templates.

### Templates

- Native control flow (`@if` / `@for` / `@switch`) — no `*ngIf` / `*ngFor` / `*ngSwitch`.
- `class` / `style` bindings — no `ngClass` / `ngStyle`.
- `async` pipe for observables.
- Don't assume globals (`new Date()`) in templates — precompute in the component.

### UI

- Optimus UI for forms/dialogs/toasts; component SCSS (BEM + tokens from `src/styles/`) for layout/spacing/typography.
- `MessageService` provided globally; `ConfirmationService` per-component (Optimus UI dialog scope).
- DetailHeader on every detail page; EmptyState on every list/dashboard empty section (consistency).

### Shared patterns

- `shared/contact.ts` — anti-spam contact util. Email split into `EMAIL_USER`/`EMAIL_HOST`/`EMAIL_TLD`; `emailDisplay()` returns `user [at] host [dot] tld` (never `@` in DOM); `openContactEmail(subject)` reconstructs `mailto:` at click via `URLSearchParams`; `phoneDisplay()` for phone. Consumed by `/about` Company tab.
- `shared/repo.ts` — `FRONTEND_REPO_URL`, `BACKEND_REPO_URL`, `SPONSORS_URL` constants. Use these everywhere instead of inline literals.
- `shared/app-version.ts` — `APP_VERSION` derived from `package.json` at build time (`resolveJsonModule + esModuleInterop` in `tsconfig.json`). Bumping `package.json` propagates automatically.
- `parseRetryAfterSeconds(headers)` (`features/auth/shared/`) — RFC 7231 parser used by login / register / forgot-password countdowns.
- `applyServerError` + `FieldErrors {[k]: string[]}` — every form maps DRF validation errors with this idiom. Recognised top-level codes (e.g. `team_quota_exceeded`, `pending_request_exists`) get dedicated branches; everything else falls through to `fields` flattening.
- `history.state` for ephemeral PII between routes (e.g. email after register/forgot) — avoids leaking via querystring/referrer.
- `queryParams` for bookmarkable filters (e.g. `/events/new?program=42`).

### Accessibility

- Must pass AXE; meet WCAG AA (focus management, contrast ≥ 4.5:1, ARIA labels on icon-only buttons).

### Formatting

Prettier: 100-col, single quotes, Angular parser for `*.html`. 2-space indent (`.editorconfig`).

## Tests (Vitest)

- Most specs use `overrideComponent({ set: { template: '', imports: [] } })` to bypass Optimus UI rendering and test logic only via a `ProtectedFields` helper interface that exposes signal getters / methods.
- ngOnInit fires API calls — set mocks BEFORE `fixture.detectChanges()`. The common pattern is a `setup({ ...overrides })` helper that recreates the TestBed per test for isolation.
- AuthService mocks need `refreshMe: vi.fn()` (used after team mutations).
- `Me` fixtures must include `team_quota: { used, max, can_create }` and `is_superuser` (both required in the codegen; `is_superuser` drives the admin-link / `superuserGuard` gating).
- **`vi.fn()` with setter usage** (e.g. `Object.defineProperty(window, 'location', {value: { set href(v){ spy(v) } }})`) needs an explicit generic under TS strict: `vi.fn<(v: string) => void>()`. Bare `vi.fn()` resolves to `Mock<Procedure|Constructable>` and TS rejects the call site.
- **Router stub**: use `provideRouter([])` AND patch `events` via `Object.defineProperty(router, 'events', { value: subject.asObservable() })`. Fully replacing the `Router` token (`{ provide: Router, useValue: ... }`) breaks `RouterLink`/`RouterLinkActive` directives at DI resolution.
- **`vi.mock` / `vi.spyOn` are blocked** for relative-import ESM bindings under the Angular unit-test runner. Stub `window.location` (with try/finally restore) to observe `mailto:` side effects instead.
- **Optimus UI `<p-tabs>` under jsdom** requires a `ResizeObserver` polyfill at the top of the spec file. Copy the pattern from `about-page.component.spec.ts:9-17`.

## Gotchas

- **Turnstile (Cloudflare)**: the `<script>` is **not** in `index.html` (a third-party script on every route): `ensureTurnstileScript()` (`core/auth/turnstile-loader.ts`) injects it on demand from the render/retry loop of the forms that show a widget. Render explicitly via `window.turnstile.render(container, {sitekey})` with a retry loop (20 × 500ms) until the script is ready. Pattern shared by `RegisterComponent`, `ForgotPasswordComponent` and the magic-link mode of `LoginComponent`; `e2e/public-auth.spec.ts` checks the script stays off the other routes.
- **CSP (enforced in prod)**: the SPA is served under a strict, nonce-based `Content-Security-Policy` defined in `deploy/nginx/tm-frontend.conf` (the `index.html` location) — **enforced**, not Report-Only, since 2026-06-11; violations report to Sentry via a `report-uri` the runtime-fetch script derives from the Sentry DSN. `script-src` has **no `'unsafe-inline'`** (inline `<script>` must carry `'nonce-$request_id'`). When you add an external resource you MUST widen the matching directive or it is silently blocked in prod: a new API/S3/analytics origin → `connect-src`; remote images → `img-src` (own API images e.g. team logos are already allowed via `https://tm-api.foxugly.com`); third-party widgets → `script-src`/`frame-src` (Cloudflare Turnstile is allowlisted). Inline `on*` handlers are narrowly re-allowed via `script-src-attr 'unsafe-inline'` (Turnstile relies on it) — do **not** lean on that for app code. Rollback = rename the header to `Content-Security-Policy-Report-Only` and redeploy. After any policy-touching change, verify against the Sentry CSP reports.
- **NG8107**: `?.` on non-nullable codegen types — drop the `?.` when the field is required by the schema.
- **Windows LF→CRLF** git warnings on every commit are noise, not errors.
- **Reset password URL**: `/auth/reset-password/:key` (no trailing slash). `:key` is `uid-token` with a dash — treat as opaque.
- **Magic-link URL**: `/team-join-requests/magic-action/:token` (frontend route) ≠ `/api/v1/join-magic/:token/` (API endpoint). Don't conflate.
- **Codegen single-request-parameter**: the client is generated with `useSingleRequestParameter=true`, so every method takes one typed `*RequestParams` object (`eventsList({ dateGte, referProgram })`, `teamsPartialUpdate({ id, patchedTeam })`). Adding a backend query filter just adds an optional field to the params interface — no argument-order shift, no call-site breakage. Field names come from the `*RequestParams` interfaces in `src/app/api/api/*.serviceInterface.ts`.
- **Accept-Language**: `languageInterceptor` (`src/app/core/i18n/`) attaches `Accept-Language: <activeLang>` on every API call so the backend can localize translatable model fields (modality.name, status.label, etc.).
- **Hamburger breakpoint = 960 px** — convention from QuizOnline-style layout. Use CSS `@media (max-width: 960px)` for the topmenu hamburger toggle.
- **Dark-mode parity**: Optimus UI dark mode is `.dark-mode` on `<html>`. New surfaces must include `:host-context(.dark-mode) { ... }` overrides — see `footer.component.scss`, `contribute-page.component.scss`, `about-page.component.scss` for the pattern.
- **`role="menu"` contract**: any element with `role="menu"` MUST support arrow-key navigation (ArrowUp/Down/Home/End) + roving tabindex. See `language-switcher.component.ts` for the reference implementation. Conversely, don't slap `role="menu"`/`role="menuitem"` on a widget that's just a grid of buttons — the team-discussions emoji picker is a plain `role="group"` of Tab-navigable `<button>`s (no menu promise, no arrow-key requirement).
- **team-discussions data load**: topic loading uses `toObservable(teamId) → switchMap` (cancels the in-flight request on team switch), the preferred pattern over a side-effecting `effect()` for data. Emoji insertion parses the editor HTML with an inert `<template>` and appends the emoji as a text node (no fragile HTML regex).
- **Rich-text editor / Quill**: never use `p-editor` (or import `quill.snow.css` globally) directly. Use `app-rich-editor` (`src/app/shared/ui/rich-editor/`) — a transparent `ControlValueAccessor` wrapper that keeps `formControlName`/`[formControl]` working and ships Quill's ~24 kB CSS in a lazy chunk (via `ViewEncapsulation.None` component style) instead of the initial bundle. Importing `quill/dist/quill.snow.css` in `src/styles.scss` would put it back in the initial bundle and blow the 1 MB budget. The wrapper's scss intentionally exceeds the per-component-style warning (4 kB); the `anyComponentStyle` error ceiling in `angular.json` is raised to 28 kB to allow this one vendored file.
