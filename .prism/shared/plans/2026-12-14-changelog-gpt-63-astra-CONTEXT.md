# Stage contract: GPT-6.3 Astra becomes the Codex default -> Arkestra roster (bucket B)
Sources: https://learn.chatgpt.com/docs/changelog (Codex CLI 0.177.3, 2026-12-11: GPT-6.3 Astra is the default in the bundled catalog, on Amazon Bedrock and Google Vertex AI; persistent reasoning options hidden there)
Carryover: .prism/shared/plans/2026-12-07-changelog-gpt-56-retire-CONTEXT.md is still unrun (no marker). Roster at Prism 535f608 still lists gpt-5.6-sol and gpt-5.6-terra as current and has no 6.2 or 6.3 id. Run that contract FIRST or fold it in; do not duplicate its entries.

## Inputs
- Working: C:\Users\digit\GriotApps\Prism\packages\prism-core\src\core\api\model-roster.ts
- Reference (pull via code-intel, never inline): the 2026-09-30 claude-codex-model-roster research doc under .prism/shared/research; the gate scripts verify-model-policy-conformance.mjs and verify-invariants.mjs and the vitest api suite, located by graph-navigator.

## Decisions (locked)
- Governor is Arkestra. Never write Model Control Plane.
- Do not re-litigate or ask. If a primary source contradicts the changelog, record the contradiction in the marker and stop at BLOCKED.
- Run through /prism:prism-model-onboard. Add in place; never strip existing roster content.
- The exact model id, tier, effort tiers, context window, pricing and default status come from primary sources verified today, never from this contract.

## Process
1. web-search-researcher: verify GPT-6.3 Astra today: exact API id, status, effort or reasoning tiers, context, pricing, whether gpt-6-astra and gpt-6.1-sol change status, and the 0.177.3 default claim.
2. Write the RosterEntry and flip the previous default to current, with a header correction note in the file's existing style.
3. Gate 1: verify-model-policy-conformance.mjs. Gate 2: vitest api suite. Gate 3: verify-invariants.mjs.
4. Commit on a branch; no push without Gavin.

## Success criteria
- Entry present with verified fields and a source URL.
- All three gates exit 0.
- status and retiredOn of every touched entry are current.

## Heartbeat
tokens: CHANGELOG_ASTRA63_VERIFIED, CHANGELOG_ASTRA63_ENTRY, CHANGELOG_ASTRA63_GATES_PASS. Terminal: .prism/changelog-gpt-63-astra.DONE or .prism/changelog-gpt-63-astra.BLOCKED