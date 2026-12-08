# AGENTS.md

Antibody: a security teammate for vibe-coded apps (URL scan, report, fix review, shield middleware). Setup and services: `README.md`.

verify: `npm run verify` (runs `npm test` then `npm run typecheck`; skips `npm run eval`, `npm run attack`, `npm run droid:check`, which can call paid or live services)
run: `npm run dev:web` (port 3000), `npm run dev:orchestrator`, `npm run dev:sample` (port 4000)
deploy: none from agents. Vercel deploys from git branches; never deploy.

## Gotchas

- One `.env.local` at the repo root (template `.env.example`). Never commit or print secrets.
- Mock mode: every integration (Photon, Chalk, Factory, GitHub, ElevenLabs) must work without keys by falling back to a mock and saying so in the UI/logs. The app must run end to end with an empty `.env.local`.
- `packages/core/src/types.ts` is the shared contract. Don't change shapes casually; every package depends on it.
- Sign-in screens (`/login`, `/signup`, GitHub + Google only) are done. Don't rebuild them. GitHub OAuth contract: `apps/web/src/app/api/auth/GITHUB.md`. Google is `/api/auth/google` with cookie `ab_oauth_google`. Leave `SessionUser.id` a number.
- Next.js 16 has breaking changes vs older versions. Read `node_modules/next/dist/docs/` before writing Next code.
- Relative TS imports use explicit `.ts` extensions. Packages import each other as `@antibody/<name>`.
- Dev machines run Windows (Git Bash / PowerShell). Use cross-platform Node APIs, not shell-specific scripts.
- Chalk CLI: `%USERPROFILE%\.chalk\bin\chalk.exe`. Attack scripts run as `node attacks/<script>.ts`.
- LLM call sites and cost notes: `docs/llm-costs.md`.

## Rules

- Safety: scans that actively probe, and attack scripts, may only target hosts in `ANTIBODY_VERIFIED_DOMAINS`. Never target anything else.
- Fail safe: if Chalk is slow or unreachable, the shield's local engine decides with the same rules. The shield must never error or take the app down.
- **Git:** don't commit or push unless a human asks. Cursor's `Co-authored-by` line is fine (we use Cursor for our track). No Claude co-author or "Generated with Claude Code" lines in commits or PRs.
- Keep it small: no new dependency when a few lines will do.
- Before editing a file over 800 lines, split out the part you are changing into its own module (behaviour unchanged, verify passes), then make the change.
- Record standing decisions in docs/DECISIONS.md when they are made.
