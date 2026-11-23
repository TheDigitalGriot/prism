# Changelog contract: GPT-6.2 Astra + GPT-6.2 Sol, Sol default in Codex CLI 0.171.0 (bucket B, Arkestra roster)
Supersedes 2026-11-19-changelog-gpt62-astra-sol-CONTEXT.md (never run, no marker). Reuse its gates; this contract adds the 0.171.0 default fact.
Sources: https://learn.chatgpt.com/docs/changelog entries 2026-11-17 (GPT-6.2 Astra and Sol in Work and Codex; Ultrafast for Pro) and 2026-11-20 (Codex CLI 0.171.0: GPT-6.2 Sol and Astra added to model catalogs, Sol the default catalog selection, #62106).
## Inputs
Working: C:\Users\digit\GriotApps\Prism\packages\prism-core\src\core\api\model-roster.ts ; C:\Users\digit\GriotApps\Prism\scripts\verify-model-policy-conformance.mjs ; C:\Users\digit\GriotApps\Prism\scripts\verify-invariants.mjs
Reference (code-intel only, never inlined): RosterEntry for gpt-6.1-sol (currently status default) and gpt-6-astra; roster header corrections 1-6; .prism/shared/research GPT-6 generation notes.
## Decisions (locked, do not re-litigate or ask)
- Gap measured 2026-11-23 at Prism HEAD aaa259f (v5.1.0, local equals origin): zero gpt-6.2 ids in model-roster.ts.
- Never invent an id: ids, effort tiers, context, pricing come only from primary sources verified today. The changelog gives display names only.
- 0.171.0 says Sol is the default catalog selection. If the researcher confirms the exact id and that the CLI default moved, demote gpt-6.1-sol from default to current and add a numbered header correction, same pattern as correction 6. If not confirmed, leave defaults untouched.
- Ultrafast is a plan-tier mode: record as a note, not a model id.
## Process
1. Run /prism:prism-model-onboard in C:\Users\digit\GriotApps\Prism.
2. Dispatch web-search-researcher: confirm exact API ids, Codex CLI default as of 0.171.0, effort tiers, context window, pricing for GPT-6.2 Sol and Astra from OpenAI primary sources.
3. Write the RosterEntry for each verified model, with source URL and verified date.
4. Gate 1: node scripts/verify-model-policy-conformance.mjs
5. Gate 2: the vitest api suite in packages/prism-core
6. Gate 3: node scripts/verify-invariants.mjs
7. Commit on a branch, no push unless all gates are green. Write the marker.
## Success criteria
- Both models in model-roster.ts with source URL and date, or a documented reason one is not yet API-addressable.
- Default status reflects primary source for 0.171.0.
- All three gates print their OK tokens.
## Heartbeat
tokens: STEP_1_OK .. STEP_7_OK ; terminal marker .prism/changelog-gpt62-sol-default.DONE or .prism/changelog-gpt62-sol-default.BLOCKED
