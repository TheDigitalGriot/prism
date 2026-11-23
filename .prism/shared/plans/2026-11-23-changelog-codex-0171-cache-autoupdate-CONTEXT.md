# Changelog contract: Codex CLI 0.170-0.171 plugin cache refresh + marketplace auto-update setting (bucket A)
Extends 2026-11-19-changelog-codex-0169-marketplace-CONTEXT.md (never run, no marker): run it as one pass with this one, add only.
Sources: https://learn.chatgpt.com/docs/changelog entries 2026-11-18 (Codex CLI 0.170.0: Simplify non-curated plugin cache refreshes, #61129) and 2026-11-20 (Codex CLI 0.171.0: Add and preserve the marketplace auto-update setting, #61286).
## Inputs
Working: C:\Users\digit\GriotMeta\digital-griot-skills\griot-plugin-update\SKILL.md (Codex marketplace rows near lines 70, 164-189)
Reference (code-intel only): C:\Users\digit\GriotApps\Prism\skills\griot-agent-architect (read from the Prism repo, never the mirror or cloud snapshot); the 2026-11-19 marketplace contract.
## Decisions (locked, do not re-litigate or ask)
- Grounded 2026-11-23: griot-plugin-update mentions no marketplace auto-update setting and nothing about non-curated cache refresh behaviour. The only grep hit for auto is an unrelated line 83 (no auto-merge). Gap is documentation, no code break found.
- Do not assume either change alters the same-version STALE rule (version string only, openai/codex#21138). Verify.
- Standalone skills follow the griot-plugin-update two axes: repo commit plus redeploy, no plugin cache.
## Process
1. Run /prism:griot-agent-architect from C:\Users\digit\GriotApps\Prism and its bundled validator.
2. Dispatch web-search-researcher: read the 0.170.0 and 0.171.0 release notes and PRs 61129 and 61286 on GitHub openai/codex for exact semantics: config key name, default, whether our git marketplaces (prism-marketplace) are affected, whether cache refresh changes the stale-pin caveat.
3. Add the verified facts in place to griot-plugin-update SKILL.md next to the Codex marketplace rows (add only, never strip).
4. Re-run the validator.
## Success criteria
- SKILL.md carries the verified facts with source URL and date; validator passes; git diff shows additions only.
## Heartbeat
tokens: STEP_1_OK .. STEP_4_OK ; terminal marker .prism/changelog-codex-0171-cache-autoupdate.DONE or .prism/changelog-codex-0171-cache-autoupdate.BLOCKED
