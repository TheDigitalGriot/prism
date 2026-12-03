# Changelog contract: Arkestra roster vs Claude Code 2.1.332 and 2.1.334 model changes (bucket B)
Sources: https://code.claude.com/docs/en/changelog (2.1.334 2026-12-01 verbatim; 2.1.332 2026-11-25 via model-extracted summary, verify).
## Inputs
Working: C:\Users\digit\GriotApps\Prism\packages\prism-core\src\core\api\model-roster.ts ; C:\Users\digit\GriotApps\Prism\scripts\verify-model-policy-conformance.mjs
Reference (code-intel only, never inlined): Claude Code model-config and costs docs; prior haiku-5-5 onboarding evidence in .prism/changelog-haiku-5-5-progress.txt.
## Decisions (locked, do not re-litigate or ask)
- Grounded 2026-12-02 at Prism HEAD e04c733 (v5.1.0): model-roster.ts lists OpenAI entries only (gpt-6.1-sol default, gpt-6-astra, gpt-6-luna, gpt-5.6 line, gpt-5.5 legacy); no claude-sonnet-5-5, claude-opus-5-5 or claude-haiku-5-5 rows. The only Claude 5.5 ids in the repo are in verify-model-policy-conformance.mjs.
- Claims to verify: (1) modelPricing gains cacheWrite5m, cacheWrite1h and, for Haiku 5.5, longPrompt; gateway pricing.overrides gains cache_write_5m, cache_write_1h, long_prompt (2.1.334); (2) auto-compact per-model auto setting moves to near 400K on most current 1M models, with an Auto-compact window row in /config and /autocompact (rolling out); (3) sonnet on Agent Platform and Foundry resolves to Sonnet 5.5, Foundry opus to Opus 5.5, sonnet on Bedrock stays at Sonnet 4.5, Foundry Sonnet 4 / Opus 4 / Opus 4.1 treated as retired (2.1.332).
- Decide from evidence whether the roster should carry Claude entries and these fields at all; if not, record why and finish with .DONE and no edits. Never invent ids.
## Process
1. Run /prism:prism-model-onboard in verify mode for the Claude 5.5 line.
2. Verify claims 1-3 today against primary sources with web-search-researcher.
3. If a RosterEntry change is warranted, write it in model-roster.ts with status and retiredOn current.
4. Pass the three gates: verify-model-policy-conformance.mjs, the vitest api suite, verify-invariants.mjs.
5. Leave the diff uncommitted for Gavin.
## Success criteria
- Claims 1-3 each marked verified or unverified with source URL; any roster edit passes all three gates; or an explicit no-change record.
## Heartbeat
tokens: STEP_1_OK .. STEP_5_OK ; terminal marker .prism/changelog-cc-2134-claude55-pricing-compact.DONE or .prism/changelog-cc-2134-claude55-pricing-compact.BLOCKED
