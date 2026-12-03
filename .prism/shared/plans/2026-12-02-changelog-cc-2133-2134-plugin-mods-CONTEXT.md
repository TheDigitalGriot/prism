# Changelog contract: Claude Code 2.1.333-2.1.334 plugin, skill and mod surface (bucket A)
Sources: https://code.claude.com/docs/en/changelog (2.1.334 dated 2026-12-01 read verbatim but cut off mid-section; 2.1.333 dated 2026-11-30 read only via a model-extracted summary). Verify both against the primary page and the raw https://raw.githubusercontent.com/anthropics/claude-code/main/CHANGELOG.md before writing anything.
## Inputs
Working: C:\Users\digit\GriotMeta\digital-griot-skills\griot-plugin-update\SKILL.md ; C:\Users\digit\GriotApps\Prism\skills\griot-agent-architect (SKILL.md, references/hook-events.md, references/cowork-compatibility.md)
Reference (code-intel only, never inlined): Claude Code plugin, hooks and mods docs; contract 2026-11-30-changelog-cc-2131-plugin-marketplace-CONTEXT.md (covers PreSkillShellCommand, server:skill, optionalDependencies; do not duplicate).
## Decisions (locked, do not re-litigate or ask)
- Grounded 2026-12-02 at Prism HEAD e04c733 (v5.1.0, equals origin/main): griot-agent-architect has zero hits for --json on plugin validate, session.load, ui.key, server:skill; griot-plugin-update has zero for --json, Built-in, REVIEW.md, onFailure.
- Documentation gap only; no code break found. Add only, never strip or rewrite existing content.
- Facts to verify then add: (1) claude plugin validate gains a Runs list and --json (2.1.333); (2) /plugin gets a Built-in tab, and stickers, radio, spinner tips, example prompts, tab-title mark run as built-in plugins that can be turned off (2.1.333); (3) mod events session.load (vetoable), session.state, ui.key, session.end reason unload (2.1.333); mod placement full and Client autoFocus (2.1.334); (4) /code-review honours folder-level REVIEW.md and REVIEW.md above a committed change (2.1.333-334); (5) a plugin SessionStart hook can now fire late so a mod on that event can hear it twice; managed PostToolUse hooks now return an error to Claude when a tool cannot use a rewrite (2.1.334).
- Standalone skills follow the griot-plugin-update two axes: repo commit plus redeploy, no plugin cache.
- Headless run needs Bash(bash:*) or the exact validator script path in allowedTools, passed as ONE comma value, flags before -p (see sibling contract cc-2133-allowedtools-launcher).
## Process
1. Run /prism:griot-agent-architect from C:\Users\digit\GriotApps\Prism and its bundled validator scripts/validate-skill.sh.
2. Dispatch web-search-researcher to confirm the five fact groups against the primary page and raw CHANGELOG.md, with versions and dates.
3. Add verified facts in place to griot-agent-architect references (hook-events.md, cowork-compatibility.md) and the Claude rows of griot-plugin-update SKILL.md, each with source URL and date. Drop any fact that fails verification and say so.
4. Re-run the validator.
5. Leave the diff uncommitted for Gavin.
## Success criteria
- Every added fact carries source URL and date; validator passes; git diff shows additions only; unverified facts are listed, not added.
## Heartbeat
tokens: STEP_1_OK .. STEP_5_OK ; terminal marker .prism/changelog-cc-2133-2134-plugin-mods.DONE or .prism/changelog-cc-2133-2134-plugin-mods.BLOCKED
