# Stage contract: Codex GPT-5.6 Sol/Terra retirement -> Arkestra roster (bucket B)
Source: https://learn.chatgpt.com/docs/changelog (2026-12-02 entry: Retiring GPT-5.6 Sol and Terra in Codex)

## Inputs
- Working: packages/prism-core/src/core/api/model-roster.ts ; the api vitest suite ; scripts verify-model-policy-conformance.mjs and verify-invariants.mjs
- Reference (via code-intel, never inlined): model policy docs, roster header corrections list, .prism/shared/research GPT-6 notes

## Decisions (locked, do not re-litigate or ask)
- Run /prism:prism-model-onboard. Arkestra (the Governor) owns the roster.
- Entries gpt-5.6-sol and gpt-5.6-terra: status retiring/retired with retiredOn set from the primary source (picker removal 2026-12-02, forced thread switch 2026-12-23); confirm which date the source treats as retirement.
- Reported successors: gpt-5.6-sol -> gpt-6.2-sol, gpt-5.6-terra -> gpt-6.1-terra. Neither id is in the roster today (only gpt-6.1-sol, gpt-6-astra, gpt-6-luna). Add them ONLY after web-search-researcher confirms id, status, effort tiers, context and pricing today. Never write from memory.
- gpt-5.6-luna is not named in the changelog: leave untouched.

## Process
1. Verify today with web-search-researcher against the Codex changelog, OpenAI model docs and pricing pages; record URLs.
2. Update the two retiring entries (status, retiredOn, notes naming the successor).
3. Write RosterEntry for each confirmed successor; place on the right provider chain; update the roster header corrections list and policy/docs.
4. Check whether gpt-6.1-sol is still the Codex CLI default; adjust notes only if the source says so.
5. Pass three gates: node verify-model-policy-conformance.mjs ; the vitest api suite ; node verify-invariants.mjs.
6. Commit on a branch, no push without Gavin.

## Success criteria
- Roster has retiring dates for 5.6 sol/terra and verified entries for the successors, or an explicit note that a successor could not be verified.
- All three gates exit 0.

## Heartbeat
tokens: CHANGELOG_GPT56_VERIFIED, CHANGELOG_GPT56_ROSTER_WRITTEN, CHANGELOG_GPT56_GATES_PASS. Terminal: .prism/changelog-gpt56-retire.DONE or .prism/changelog-gpt56-retire.BLOCKED