# Changelog contract: headless launcher vs Claude Code 2.1.333 --allowedTools and --tools single-value rule (bucket A)
Source: https://code.claude.com/docs/en/changelog (2.1.333, 2026-11-30; read only via a model-extracted summary, so verify first).
## Inputs
Working: every launcher script or skill that passes --allowedTools or --tools to claude.exe -p; search C:\Users\digit\GriotApps\Prism\scripts, the prism-spectrum skill and C:\Users\digit\GriotMeta\digital-griot-skills\griot-plugin-update\SKILL.md.
Reference (code-intel only, never inlined): Claude Code CLI reference docs for --allowedTools and --tools.
## Decisions (locked, do not re-litigate or ask)
- Claim to verify: --allowedTools and --tools can stop the launch when given as several separate values; use one value such as Read,Edit,Write (comma-joined, one argument).
- Known drift (2026-11-30 drift ledger): a headless acceptEdits run cannot execute validate-skill.sh unless Bash(bash:*) or the exact script path is in allowedTools. The fix keeps that allowance, now as a single comma-joined value.
- Adjust in place only; never strip existing launcher content.
## Process
1. Dispatch web-search-researcher to confirm the exact 2.1.333 semantics and syntax.
2. Use code-intel (graph-navigator / codebase-locator) to list every place a launcher or skill passes --allowedTools or --tools with multiple values.
3. For each hit, show the one-line change to a single comma-joined value, then apply it in place.
4. Run a harmless headless claude.exe -p smoke test with the new form and confirm it launches.
## Success criteria
- Every multi-value use is converted or listed as not found; the smoke test launches; diff is minimal; nothing committed.
## Heartbeat
tokens: STEP_1_OK .. STEP_4_OK ; terminal marker .prism/changelog-cc-2133-allowedtools-launcher.DONE or .prism/changelog-cc-2133-allowedtools-launcher.BLOCKED
