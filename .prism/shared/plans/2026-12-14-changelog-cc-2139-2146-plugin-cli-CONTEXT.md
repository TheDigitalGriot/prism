# Stage contract: Claude Code 2.1.339-2.1.346 plugin and headless-CLI mechanics -> griot-plugin-update + griot-agent-architect (bucket A)
Sources: https://code.claude.com/docs/en/changelog
- 2.1.339 (12-07): /plugin install name@marketplace installs at user scope at once; open sessions load new plugins without /reload-plugins; edits to a plugin from a local marketplace folder ask first in default and accept-edits modes.
- 2.1.340 (12-08): third-party marketplace listing edits reach you only with a new version or a reinstall; skills, commands and agents with frontmatter over 64 KB do not load; plugin downloads fail when git cannot apply an insteadOf rewrite; accept-edits asks before every mv, so headless or scheduled runs need an allow rule such as Bash(mv *).
- 2.1.341 (12-09): claude -p stops before continuing another account session; use --allow-account-switch or CLAUDE_CODE_DISABLE_ACCOUNT_DIALOG=1.
- 2.1.345 (12-10): claude plugin install fixed for official plugins on a fresh machine; /release-notes renamed /changelog.
- 2.1.346 (12-11): claude -p exits 1 when a skill or command cannot build its prompt; claude plugin validate reports bin/ files as a note so --strict no longer fails on them.
Grounding: Prism 535f608 (v5.1.0) has no skill, agent or command with frontmatter over 16 KB, so the 64 KB rule does not bite today. griot-plugin-update SKILL.md has no hit for reload-plugins, user scope, the new-version-only rule, or --allow-account-switch.

## Inputs
- Working: C:\Users\digit\GriotMeta\digital-griot-skills\griot-plugin-update\SKILL.md (repo copy); the headless launcher scripts under C:\Users\digit\GriotApps\Prism\scripts that call claude -p.
- Reference: C:\Users\digit\GriotApps\Prism\skills\griot-agent-architect (read from the Prism repo only, never the marketplace mirror or cloud snapshot) and its bundled validator.

## Decisions (locked)
- Route every skill or plugin-structure change through /prism:griot-agent-architect, device-side from the Prism repo.
- Respect griot-plugin-update's two axes: standalone skills end at repo commit plus ~/.claude/skills redeploy; marketplace plugins use the cache and sync path. Never run plugin steps on a standalone skill.
- Add in place only; never strip content. Do not re-litigate or ask.
- Launcher change: add --allow-account-switch handling and the mv allow rule only where a headless run needs them; no blanket permission widening.
- Verify each fact against the primary changelog today before writing it.

## Process
1. web-search-researcher: confirm each bullet above against the live changelog.
2. griot-plugin-update: add a short mechanics note under the right axis (user-scope install, no reload needed, new-version-or-reinstall rule for marketplace listing edits, insteadOf failure).
3. griot-agent-architect: add the 64 KB frontmatter ceiling and the validate bin/ note as guidance in the skill's own structure; run its bundled validator.
4. Launchers: add the account-switch handling and the mv allow rule for headless runs; test with one dry headless run.
5. Commit on a branch; no push without Gavin; ~/.claude/skills redeploy is a follow-up ruling.

## Success criteria
- Notes carry version cites; validator clean.
- A headless claude -p run completes a move and a cross-account resume without a prompt.
- Diff shows additions only.

## Heartbeat
tokens: CHANGELOG_CC2139_VERIFIED, CHANGELOG_CC2139_EDITED, CHANGELOG_CC2139_VALIDATED, CHANGELOG_CC2139_LAUNCHER_OK. Terminal: .prism/changelog-cc-2139-2146-plugin-cli.DONE or .prism/changelog-cc-2139-2146-plugin-cli.BLOCKED