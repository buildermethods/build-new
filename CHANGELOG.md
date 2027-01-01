# Changelog

Versions are numbered using the release date in `YYYY.MM.DD` format.

## 2027.1.1

- Security: updated Ruby from 3.3.6 to 3.3.14, which fixes CVE-2026-132825 and [six related vulnerabilities](https://www.ruby-lang.org/en/news/2026/11/18/multiple-vulnerabilities-in-regexp-and-string/). Apps built on an earlier version should move to Ruby 3.3.14 and redeploy, so that every web and job process restarts on it. Updating gems doesn't fix this.
- The `Gemfile` now sets the Ruby version too, so installs and hosts that don't read `.ruby-version` use the same one. When you change Ruby, update both files and run `bundle lock`.

## 2026.11.10

- Security: `db/seeds.rb` now creates the `user@test.com` and `admin@test.com` logins only in development. They used to be created in every environment, including production on the first `db:prepare` deploy. Apps built on an earlier version should delete both accounts from staging and production.
- Upgraded Rails from 8.0 to 8.1 (8.0 reached end of life on 2026-11-07) and Brakeman to 8.1.0. `config.load_defaults` stays at 8.0.
- CI now runs on `ubuntu-24.04`, because Ruby 3.3.6 isn't available on GitHub's newer `ubuntu-latest` image.

## 2026.8.10

- Adopted the [agentcanon](https://github.com/buildermethods/agentcanon) convention: `AGENTS.md` and `.agents/skills/` are now the canonical locations for agent instructions and skills, with `CLAUDE.md` and `.claude/skills` as committed symlinks pointing to them. Works across Claude Code, Codex, and any agent tool that reads the open `.agents` standard. Instructions content is unchanged.

## 2026.5.9

- Switched the database from SQLite back to PostgreSQL. Single database at `build_new_<env>` is shared by Active Record and the Solid trifecta (Queue, Cache, Cable). Connection is configurable via `DATABASE_URL` or the `DATABASE_USER` / `DATABASE_PASSWORD` / `DATABASE_HOST` / `DATABASE_PORT` env vars.
- Added `admin` boolean column to users (default `false`) and an `/admin` namespace gated by `Admin::BaseController` (admins only). Added admin Users index + show pages and a Shield-icon Admin link in the user menu when `current_user.admin` is true.

## 2026.5.8

Reset to a true blank slate.

- Replaced PostgreSQL with SQLite. Single database at `storage/<env>.sqlite3` is shared by Active Record and the Solid trifecta (Queue, Cache, Cable).
- Removed Tailwind CSS, shadcn/ui, `tw-animate-css`, Radix primitives, `lucide-react`, `class-variance-authority`, `clsx`, `tailwind-merge`, `cn()` utility, and `components.json`.
- Removed the authenticated `AppShell` (sidebar + header dropdown) and the `AuthCard` wrapper.
- Removed the system-preference dark-mode bootstrap and CSS theme variables.
- All pages are now plain unstyled HTML — pick a UI approach per app.

## 2026.4.27

Initial release.

- Rails 8 + Inertia.js + React 19 starter on PostgreSQL
- TypeScript, Tailwind CSS 4, shadcn/ui (new-york), Vite 7
- Authentication with sessions, signup, and password reset (Inertia-rendered)
- Authenticated app shell: sidebar + header with profile dropdown
- Dashboard, Settings, and Profile pages (email + password change from Profile)
- Signup captures the browser's IANA timezone and stores it on the user
- System-preference-based dark mode applied before first paint
- Mobile-responsive layouts
- `letter_opener` for previewing mail in development at `/letter_opener`
- Solid Queue, Solid Cache, and Solid Cable consolidated into the primary Postgres database (no Redis, no separate cache/cable databases)
- Per-clone database name derived from the project directory, so cloning the GitHub template gives each project its own Postgres database
- `bin/setup` → `npm install` → `bin/dev` flow for fresh template clones
