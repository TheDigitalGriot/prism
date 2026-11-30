# Changelog contract: Claude Code 2.1.331-2.1.332 plugin + marketplace + skill changes (bucket A)
Sources: https://raw.githubusercontent.com/anthropics/claude-code/main/CHANGELOG.md (2.1.331, 2.1.332; both UNDATED in the file). The docs page https://code.claude.com/docs/en/changelog is STALE (newest 2.1.311, 2026-10-26), so the dated window could not be proven; the in-file note says managed marketplaces in extraKnownMarketplaces auto-update by default on or after 2026-11-30 (opt out with autoUpdate false), which is today.
## Inputs
Working: C:\Users\digit\GriotMeta\digital-griot-skills\griot-plugin-update\SKILL.md
Reference (code-intel only, never inlined): C:\Users\digit\GriotApps\Prism\skills\griot-agent-architect (read from the Prism repo, never the mirror or cloud snapshot); prism-marketplace manifest in the Prism repo.
## Decisions (locked, do not re-litigate or ask)
- Grounded 2026-11-30 at Prism HEAD f94585b (v5.1.0): griot-plugin-update has zero hits for autoUpdate, extraKnownMarketplaces, optionalDependencies, PreSkillShellCommand, reload-plugins. griot-agent-architect has zero hits for optionalDependencies, PreSkillShellCommand, autoUpdate.
- Documentation gap only; no code break found. Add only, never strip existing content.
- Facts to verify and add (do not trust this list, verify against the primary source): (1) managed extraKnownMarketplaces auto-update default flips on or after 2026-11-30, opt-out autoUpdate false; (2) plugin manifests accept optionalDependencies (2.1.331); (3) not-cached error now points to /reload-plugins, temp_ folders no longer pile up in plugins/cache, partial plugin folders after interrupted update fixed; (4) PreSkillShellCommand hook event can refuse a skill inline shell commands; skills from MCP servers (beta) show as server:skill; computer-use is a reserved skill name on Mac; (5) claude plugin marketplace add retries on Windows virus-scanner holds.
- Known drift (2026-11-30 drift ledger): a headless acceptEdits run cannot execute validate-skill.sh unless Bash(bash:*) or the exact script path is in allowedTools. Launch with that allowance, flags before -p.
- Standalone skills follow the griot-plugin-update two axes: repo commit plus redeploy, no plugin cache.
## Process
1. Run /prism:griot-agent-architect from C:\Users\digit\GriotApps\Prism and its bundled validator (scripts/validate-skill.sh).
2. Dispatch web-search-researcher: read 2.1.331 and 2.1.332 in the raw CHANGELOG.md plus the Claude Code plugin and settings docs; recover release dates (GitHub releases or tags) and confirm the exact semantics of the five items above.
3. Add the verified facts in place to griot-plugin-update SKILL.md in the Claude marketplace rows, with source URL and date. If architect gold-standard docs need optionalDependencies and PreSkillShellCommand, add them in place there.
4. Check prism-marketplace against the auto-update default: state in one line whether Gavin machines are managed (extraKnownMarketplaces) or not.
5. Re-run the validator.
## Success criteria
- SKILL.md carries the verified facts with source URL and date; validator passes; git diff shows additions only; dates resolved or marked unresolved.
## Heartbeat
tokens: STEP_1_OK .. STEP_5_OK ; terminal marker .prism/changelog-cc-2131-plugin-marketplace.DONE or .prism/changelog-cc-2131-plugin-marketplace.BLOCKED
