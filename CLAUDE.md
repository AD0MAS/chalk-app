# Chalk – technical guide for Claude Code

Chalk is a single-user web app for running a tutoring practice (students, weekly slots, lessons, notes, payments, taxes). This repository is a sanitized public copy: it contains no real data, credentials or backups. Read before any task:

@docs/SPEC.md
@docs/DESIGN.md

## Conventions
- Code, comments, commits and identifiers in English. All UI strings in Lithuanian.
- **Design:** follow `docs/DESIGN.md`. The floating glass pill navbar (§1) is the signature element – there is no sidebar. Rounded corners everywhere, content centred.
- **Dashes:** always en dash – (never an em dash) in UI, exports, docs and commit messages.
- **Simple, readable code** – no over-engineering, no premature abstractions. Ask before adding a new dependency or service.
- **Time:** store `timestamptz`; compute weekly slots in `Europe/Vilnius` (DST-aware).
- **Single source of truth in the database:** "held" comes only from `lessons_view.effective_status`, balances only from the `student_balances` view, lesson generation only from `generate_lessons()`, cleanup of future lessons only through `prune_planned_lessons()`.
- **Access:** Row Level Security on every table. The service-role key is used only on the server (`lib/supabase/admin.ts`), never in client code.
- Next.js 16 differs from older versions – check `node_modules/next/dist/docs/` (see `AGENTS.md`) before using an API you are unsure of. `proxy.ts` replaces middleware.

## Data safety
- Back up (`npm run backup`) and get explicit confirmation before any migration (`npm run db:push`), bulk change, re-import, restore or Google Calendar change. The Supabase Free plan has no automatic backups.
- Restore only with `npm run restore -- <file>` (it asks for a typed confirmation).
- Soft-delete / archive by default; permanent delete only after an explicit confirmation in the UI.
- Google Calendar: use only the `calendar.app.created` scope; never change or delete events the app did not create.
- Backups and any real data stay in the git-ignored `private/` folder: never commit it or print its contents.
- Secrets only in `.env.local` and the hosting provider's environment variables; keep `.env.example` updated with names only. Never put real data, keys, emails or account numbers in code, tests, seeds or docs.

## Commands
- dev: `npm run dev` (http://localhost:3000)
- lint / typecheck / test: `npm run lint`, `npm run typecheck` (runs `next typegen` first), `npm test`
- build: `npm run build`
- migrations: `supabase/migrations/*.sql` → `npm run backup`, then `npm run db:push`, then `npm run db:types`
- backup / restore: `npm run backup` → `private/backups/YYYY-MM-DD_HHmm.json`; `npm run restore -- <file>`

Work in small steps; run lint, typecheck and the app before calling something done.
