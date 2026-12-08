# LLM costs

One direct LLM call exists in the repo. No Anthropic or OpenAI SDKs are used.

## Call sites

| Site | Provider / model | Notes |
|---|---|---|
| `packages/scanner/src/repo-review.ts` `askGrok` (web scan, repo review) | xAI chat completions, `grok-4.7` (OpenAI-compatible) | The only direct call. |
| `apps/orchestrator/src/fixer.ts` `DroidFixer` | Factory Droid SDK agent | Agent run, 5 min timeout. No token or model controls exposed. Left unchanged. |
| ElevenLabs voice (`apps/orchestrator/src/voice.ts`) | Voice agent API | Not an LLM prompt call. Unchanged. |
| `packages/shield`, `apps/web` | none | No LLM calls. |

## Changes to `askGrok`

| Item | Before | After |
|---|---|---|
| Prompt caching | System prompt first and constant, files after | Unchanged. xAI caches the longest unchanged prefix automatically (confirmed in xAI docs via Context7). No breakpoint option exists. |
| Model map | Model string inline | `LLM_TASKS` in `repo-review.ts`, one entry per task. `XAI_MODEL` env still overrides. |
| Small-model routing | n/a | None applied. The only task is the security audit, where a miss costs a missed vulnerability. Add small-model entries when a simple classify/extract task appears. |
| Max output tokens | 4000 inline | 4000 from `LLM_TASKS.code_audit.maxOutputTokens`. |
| Usage logging | none | `[llm] code_audit in=N cached=N out=N` via `console.info`, read from `usage.prompt_tokens_details.cached_tokens`. |

## Expected effect

Small. Each scan sends different repo files, so only the short system prompt is a cache hit. Output cost is capped at 4000 tokens. The usage log gives the first real numbers.

## Not covered by verify

`npm run eval`, `npm run attack` and `npm run droid:check` can call paid or live services. verify runs only `npm test` and `npm run typecheck`.
