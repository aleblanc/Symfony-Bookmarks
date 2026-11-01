# CLAUDE.md — Symfony Bookmarks

Read this before touching the code. It captures what exists, why, and the non-obvious constraints.

## What this project is

A self-hosted, single-user bookmark manager in PHP/Symfony/SQLite, meant to run on a Raspberry Pi 4 (~200 MB RAM). It replaces the full Linkwarden stack (Next.js + Postgres + Chromium worker + workers) with a lightweight PHP-only stack.

> **Linkwarden compatibility is NO LONGER a goal (dropped 2026-09).** It was an early constraint (hence the `{"response": …}` envelope in `/api/v1/*`), but we now ship our own **Firefox sync extension** (`extension/`) and a clean **API v2** (API Platform) is planned — see `docs/plan-api-v2-sync-bidirectionnel.md`. Don't add new Linkwarden-shaped endpoints; v1's envelope is legacy and will be deprecated.

The Linkwarden project still lives in the parent directory (`../`); its `packages/router/*.tsx` was originally mirrored for the API surface, but that is now historical only.

## Why not just use Linkwarden / Karakeep / Shiori

Explored in previous conversation. Constraints that drove the custom build:
- **RAM ≤ 2 GB** on Pi 4 → excludes Linkwarden, Karakeep (both 1.5–3 GB with Chrome workers).
- **No Docker** — plain `apt install` + `composer install` + systemd cron.
- **Two dashboards** (Perso / Pro) with independent scopes — no OSS bookmark manager does this natively.
- **Encrypted vault** (real at-rest crypto, not just a "hidden" flag) — none of the alternatives do it.
- **AI tagging** via a **remote** LM Studio on a separate machine (user has a dedicated AI box).
- Shiori would work but has no AI, no vault, no workspaces.

## Stack — why each piece

| Package | Version | Why |
|---|---|---|
| `symfony/framework-bundle` | `8.2.x-dev` | User explicitly asked for Symfony 8.2 (dev branch — 8.0 is latest stable). `minimum-stability: dev + prefer-stable: true` in composer.json |
| `doctrine/orm` | `^3.6.7` | User pinned these versions; ORM v3 uses attribute mapping natively |
| `doctrine/dbal` | `^4.4.3` | Doctrine v4 for SQLite driver |
| `symfony/ai-bundle` + `symfony/ai-agent` + `symfony/ai-lm-studio-platform` | `>=0.10` | User wants official Symfony AI abstraction, not a hand-rolled OpenAI client. Config in `config/packages/ai.yaml` declares platform `lmstudio` + two agents (`tagger`, `summarizer`). |
| `aleblanc/simple-cron-scheduler` | `^0.2.0` | User's own package. **No Symfony Messenger** — user explicitly rejected it. Background work is plain periodic commands driven by cron |
| `fivefilters/readability.php` | `^4.1` | Pure-PHP readable extraction, always available (no Chrome needed). **API v4 note**: `Configuration` uses `originalURL:` (capital URL) not `originalUrl:`; `Readability::parse()` returns an `Article` with public readonly properties `->title`, `->textContent`, `->excerpt` — no `getTitle()` etc. |
| `paragonie/halite` | `^5.1` | Available for high-level crypto but the vault uses **raw `sodium_*` calls** directly (Argon2id password hashing + `crypto_secretbox` AEAD) — simpler and one less abstraction |
| `symfony/monolog-bundle` | `^4.1` | 4 named channels: `archive`, `ai`, `cron`, `api` — declared in `config/packages/monolog.yaml`. Injected as `@monolog.logger.<channel>` in services.yaml |
| `phpstan/phpstan` + `phpstan-doctrine` + `phpstan-symfony` | level 8 | Must stay green on every commit — no baseline entries |
| `friendsofphp/php-cs-fixer` | | `@Symfony:risky` + `declare_strict_types` + `strict_param`. `composer cs-check` / `composer cs-fix` |

## No user auth in v1

Explicit user requirement. There is **no** `User` entity, no Security firewall, no login form. Protection is expected to be upstream (nginx `auth_basic`, VPN, LAN-only).

The API has one optional guard: `ApiTokenSubscriber` (in `src/EventSubscriber/`). If `APP_API_TOKEN` env is set, requests to `/api/*` need `Authorization: Bearer <token>`; if empty, all requests pass. A browser extension can then always send its Bearer header without breaking dev. Note: in the real deployment the whole app sits behind nginx **basic-auth** (htpasswd), so the extension authenticates with `Authorization: Basic …` and `APP_API_TOKEN` is typically left empty.

## Architecture at a glance

```
Browser extension (Linkwarden) ──┐
                                 │  Bearer token
Web UI (Twig)  ──────────────────┼──► /api/v1/* (Linkwarden envelope)  ──► SQLite + FTS5
                                 │       │                                   │
                                 │       │ writes Link(status=pending)       │
Cron (simple-cron-scheduler)     │       ▼                                   │
  ├── app:index-pending  ──────┼──► ArchiveRunner ──► ReadableExtractor    │
  │                              │                  └── SingleFile/PNG/PDF ──┼── skipped if no Chrome
  └── app:ai-tag-pending   ──────┼──► AutoTagger ──► LM Studio (remote)      │
                                 │                                           │
                                 ▼                                           │
                            Session-scoped:                                  │
                            - CurrentDashboard (Perso / Pro)                 │
                            - VaultSession (unlocked keys, 15 min TTL)  ─────┘
```

**Key insight**: `Link.status` and `Link.aiStatus` are the queue. The cron commands poll `WHERE status='pending'` — no Messenger transport, no broker, nothing to install beyond cron.

## The Chrome auto-detection contract

`src/Service/ChromeDetector.php` — reproduces the exact candidate list the user pasted. `availableFeatures()` returns a fixed-shape array that:
- Twig reads via `archive_features()` (see `FeaturesExtension`) to hide checkboxes in `templates/links/new.html.twig`.
- Each `AssetArchiverInterface` reads via its own `isEnabled()` to skip itself in `ArchiveRunner`.

**Never** call `Process` directly on Chromium anywhere else — always through an archiver that checks `isEnabled()` first.

## File layout

```
src/
├── Command/                    # 5 CLI commands (index-pending [--reindex], ai-tag-pending [--retry-failed], ai-summarize-pending [--retry-failed], create-vault, generate-secrets)
├── Controller/
│   ├── Api/                    # /api/v1/* — envelope {"response": ...} (legacy Linkwarden shape; API v2 planned)
│   └── Web/                    # Twig UI controllers
├── Entity/                     # 6 entities: Dashboard, Vault, Collection, Tag, Link, ArchiveAsset
├── EventListener/              # EncryptLinkListener (Doctrine lifecycle) for vault
├── EventSubscriber/            # ApiTokenSubscriber (optional Bearer guard)
├── Repository/                 # 6 repos with named methods (NEVER put queries in controllers)
├── Service/
│   ├── Ai/                     # AutoTagger wraps @ai.agent.tagger from ai-bundle
│   ├── Archiver/               # ArchiveRunner + 3 archivers + ReadableExtractor
│   ├── Favicon/
│   ├── Import/                 # Netscape HTML bookmarks importer
│   ├── Search/                 # LinkSearch (SQLite FTS5)
│   ├── Vault/                  # VaultCipher (sodium_*) + VaultSession
│   ├── ChromeDetector.php
│   └── CurrentDashboard.php
└── Twig/                       # FeaturesExtension exposes archive_features(), all_dashboards(), current_dashboard()

templates/                      # snake_case names, _prefix for partials
migrations/                     # initial migration seeds Perso + Pro dashboards and builds FTS5 index
tests/SmokeTest.php             # data-provider smoke test on every public URL + API endpoint
extension/                      # Firefox (Android+desktop) sync extension (MV2, web-ext); own JS toolchain, excluded from PHPStan/cs-fixer/PHPUnit
```

**Firefox extension** (`extension/`) — MV2, built with `web-ext` (plain unminified
JS/HTML/CSS, **no build step**; own toolchain, excluded from PHPStan/cs-fixer/PHPUnit).
Published on AMO as "Symfony Bookmarks Sync". Two roles:

1. **Desktop native sync**: two-way sync between the Symfony server and the browser's
   **native** bookmarks. ⚠️ The `browser.bookmarks` API **does not exist on Firefox for
   Android** (verified 2026-09) → native sync is **desktop-only**; the code feature-detects
   `browser.bookmarks` and degrades on Android. Reconciliation (`guidMap`, diff,
   last-write-wins) is in `lib/sync.js`; the pull/push review UI is `review.html`.
2. **The dashboard** (`dashboard.html` / `dashboard.js`) = the home/new-tab page. It reads
   its OWN store from the API (`GET /api/v1/tree`, cached 24h in `storage.local`,
   stale-while-revalidate in `lib/store.js`) → needs **no** bookmarks API, works on Android.
   This dashboard is the home page of the **custom Android build** — see the separate
   **`firefox-bookmarks`** repo (a custom Fenix APK bundling this extension + uBlock Origin,
   with this dashboard forced as the home).

Recent dashboard behavior (v1.2.0):
- Search Enter: an `http(s)://` input navigates directly (else first bookmark match, else Google).
- Home lists root folders that have links **anywhere in their subtree** (not only direct links).
- No blank page on cache expiry: `store.js refresh()` validates the response (`dashboards`
  present) before caching, so a bad/empty HTTP 200 can't clobber a good cache.
- Pull/Push buttons on the dashboard toolbar (open `review.html`) — **desktop-only**, hidden on
  Android (native sync needs `browser.bookmarks`).
- **Android-only update banner** (`getPlatformInfo().os === "android"`): once/day, compares the
  installed APK version to the latest `aleblanc/firefox-bookmarks` GitHub release; links to the APK.
  The installed version is read from `build-version.txt`, stamped into the extension at APK build
  time by `firefox-bookmarks/firelex-patch/apply.sh` (same source as the release tag). It does NOT
  use `getBrowserInfo()` — that reports the GeckoView version, which lags `version.txt` in artifact
  mode and made the banner false-positive daily / miss real updates. `getBrowserInfo()` is only a
  fallback when the stamp is absent (stock Firefox). `installedApkVersion()` in `dashboard.js`.

Versioning: bump `manifest.json` only for an **AMO** resubmission (AMO requires a strictly
higher version). An Android-only change (bundled into the APK, not desktop-visible) doesn't need
an AMO release. API v2 sync plan: `docs/plan-api-v2-sync-bidirectionnel.md`.

## Conventions to follow (Symfony best practices, non-negotiable)

- `declare(strict_types=1);` on every PHP file.
- `DateTimeImmutable`, never `DateTime`. Columns use `datetime_immutable` type.
- **All queries live in a repository method**, never in a controller. Controllers are glue.
- Entity getters that expose a collection return `array` (via `toArray()`), never `Doctrine\Common\Collections\Collection`. See `Link::getTags()`.
- Autowiring via constructor injection. Never `$container->get()`, never `$em->getRepository(X::class)`.
- Controllers are `final` and extend `AbstractController`.
- Repositories are `final` and extend `ServiceEntityRepository` with `@extends` PHPDoc for PHPStan.
- Attribute routing (`#[Route]`), never `routes.yaml`.
- **Reverse-proxy sub-path safe URLs, always.** The app must run unchanged under a sub-path (e.g. `https://host/bookmarks/`). Symfony derives the sub-path from the `X-Forwarded-Prefix` header (proxy IP must be in `TRUSTED_PROXIES`), and `asset()` / `path()` / `url()` bake it in automatically. So **every** URL you emit must go through them — `asset('favicon.svg')`, `path('route_name')`, never a hardcoded `/foo` in HTML, JS fetches (`window.APP_BASE` is exposed for that), redirects, or generated files. Anything served as a **static file** (e.g. a `.webmanifest`) can't see the prefix — render it through a controller/Twig so `asset()`/`basePath` inject it (see `ManifestController` + `templates/site.webmanifest.twig`).
- Templates: `snake_case`, partials prefixed with `_`.
- `readonly` on injected service properties.
- PHPStan level 8 must stay green. If you add a service that expects a specific interface not yet available, wire it explicitly in `services.yaml` — don't rely on autowiring for it.

## Known gotchas

1. **`foreign_keys` PRAGMA now enforced.** `src/Doctrine/SqliteForeignKeysMiddleware.php` (registered in services.yaml with tag `doctrine.middleware`) runs `PRAGMA foreign_keys = ON` on every connection, so the schema's `ON DELETE CASCADE` is honoured — deleting a Collection now cascades to its Links. Before this fix, deleting a collection left orphan links pointing at a missing row, which crashed `app:index-pending` with `EntityNotFoundException` when `EncryptLinkListener` loaded `link.getCollection()` during flush. Defense-in-depth: `findPendingArchive`/`findPendingAiEnrichment` INNER JOIN the collection so any pre-existing orphan is skipped, not fatal. Clean up legacy orphans with: `php bin/console dbal:run-sql "DELETE FROM links WHERE collection_id NOT IN (SELECT id FROM collections)"`. `journal_mode=WAL` is still NOT set (separate perf TODO, non-blocking).

2. **Symfony version display shows 8.1.6** even though composer.json requires `8.2.x-dev` for several components. This is because many Symfony components don't have an 8.2 branch yet — they resolve to 8.1.x stable. This is expected and fine.

3. **`ai-agent` requires explicit install.** `symfony/ai-bundle` alone doesn't bring in the agent runtime — `composer require symfony/ai-agent` is separate. If `debug:container ai.agent.tagger` fails, that's why.

4. **Recipe files auto-created by Flex** for `ai-generic-platform` and `ai-lm-studio-platform` (in `config/packages/`) were **deleted** because they overrode our `ai.yaml`. If you re-run `composer require` on those packages, delete their yaml files again.

5. **Test DB is separate.** `.env.test` inherits `.env`'s DATABASE_URL but adds suffix `_test%env(default::TEST_TOKEN)%` — so the file is `var/data_test.db`. If a test fails with "no such table", run `APP_ENV=test php bin/console doctrine:migrations:migrate --no-interaction`.

6. **Vault encryption is opt-in per Collection.** A `Link` is only encrypted if `link.getCollection().getVault() !== null` AND the vault is unlocked in the current session. Persisting to a locked vault throws. Loading from a locked vault returns `[locked]` placeholders (see `EncryptLinkListener`).

7. **Netscape import** creates or reuses collections named after `<H3>` folders, all scoped to the currently active dashboard.

## Common commands

```bash
# Dev server
symfony server:start -d              # or: php -S 127.0.0.1:8000 -t public

# DB
php bin/console doctrine:migrations:migrate --no-interaction
APP_ENV=test php bin/console doctrine:migrations:migrate --no-interaction

# Background workers (would be cron on Pi)
php bin/console app:index-pending --limit=20
php bin/console app:ai-tag-pending --limit=20

# One-time setup
php bin/console app:generate-secrets           # prints APP_API_TOKEN to paste in .env.local
php bin/console app:create-vault mysecrets -p 'strong-password'

# Quality gates
vendor/bin/phpstan analyse --memory-limit=512M
composer cs-check
vendor/bin/phpunit
```

## Production cron entry (target machine)

One system crontab line ticks the scheduler every minute; the schedules live in code:

```
* * * * * cd /var/www/bookmarks && php bin/console scheduler:run >> var/log/cron.log 2>&1
```

Schedules are declared with `#[AsCronTask('<cron expr>', description: '...')]` on the
command classes (auto-discovered by `CollectCommandsPass` — no task list in yaml):
- `app:index-pending` — `*/5 * * * *`
- `app:ai-tag-pending` — `*/10 * * * *`
- `app:ai-summarize-pending` — `*/15 * * * *`
- `app:backup` — `0 */12 * * *` (sqlite3 `.backup` into `var/backup/`, GFS retention over age buckets 12h/24h/48h/7d/14d — oldest per bucket kept so backups age through the tiers; needs the `sqlite3` CLI, path via `APP_SQLITE_PATH`)

`config/packages/simple_cron_scheduler.yaml` only sets globals (timezone `Europe/Luxembourg`,
`log_channel: cron`). Inspect with `php bin/console scheduler:list`. Per-task `lock` (default
true) prevents overlapping runs.

## Production nginx (target machine)

```nginx
server {
    listen 443 ssl http2;
    server_name bm.example.tld;

    root /var/www/bookmarks/public;
    index index.php;

    location / {
        auth_basic "Restricted";
        auth_basic_user_file /etc/nginx/.htpasswd;
        try_files $uri /index.php$is_args$args;
    }
    location /api/ {
        auth_basic off;                     # Bearer token protects the API
        try_files $uri /index.php$is_args$args;
    }
    location ~ ^/index\.php(/|$) {
        fastcgi_pass unix:/run/php/php8.2-fpm.sock;
        include fastcgi_params;
        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
        internal;
    }
}
```

## Roadmap / future ideas

Non-committed feature ideas live in `docs/ROADMAP.md` (dead-link health check + an
"Archive" section, an "À trier" queue with AI category suggestions, a "watch for
changes" status with alerts, and yt-dlp video download). Consult it before
proposing new large features.

## The plan document

The full 30h implementation plan lives at `../docs/superpowers/plans/2026-09-06-symfony-bookmark-manager.md` (relative to this file — in the parent Linkwarden repo). Progress is 95% done; the remaining items are:
- SQLite PRAGMA listener
- `config/packages/simple_cron_scheduler.yaml` with the two schedules
- Optional Phase 10: semantic search via `sqlite-vec` extension
- README + install docs

## When in doubt

- Extension API contract → grep `packages/router/*.tsx` in the parent repo.
- Symfony AI bundle config keys → `vendor/symfony/ai-bundle/src/AiBundle.php` (search for `processAgentConfig`, `processPlatformConfig`).
- Readability.php v4 API → `vendor/fivefilters/readability.php/src/{Configuration,Readability,Article}.php`.
