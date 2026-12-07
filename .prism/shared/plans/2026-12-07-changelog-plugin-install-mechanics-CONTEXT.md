# Stage contract: plugin install mechanics -> griot-plugin-update (bucket A)
Sources: https://code.claude.com/docs/en/changelog (2.1.337: /plugin install accepts git@, https://, owner/repo; claude plugin configure/install --config refuse org-blocked plugins; claude plugin list --json adds requiredByOrganization) ; https://learn.chatgpt.com/docs/changelog (Codex CLI 0.174.0 2026-12-04: remote plugin installs and updates verify signed archives before extraction)

## Inputs
- Working: C:\Users\digit\GriotMeta\digital-griot-skills\griot-plugin-update\SKILL.md (repo copy)
- Reference: skills/griot-agent-architect in C:\Users\digit\GriotApps\Prism (read from the Prism repo), existing two-axes section of griot-plugin-update

## Decisions (locked)
- A skill change routes through /prism:griot-agent-architect, run device-side from the Prism repo.
- Respect griot-plugin-update two axes: standalone skills finish at repo commit + ~/.claude/skills redeploy; marketplace plugins use the cache/sync path.
- Add in place only; never strip content. Add a short mechanics note: git-address install forms, org-blocked refusal, requiredByOrganization in list --json, and Codex signed-archive verification (a failed signature check is a hard stop, not something to bypass).
- Verify each fact against primary docs today before writing.

## Process
1. Verify with web-search-researcher.
2. Add the note under the right axis in SKILL.md; run architect validator.
3. Commit the skills repo change on a branch, no push without Gavin; redeploy to ~/.claude/skills is a follow-up ruling.

## Success criteria
- SKILL.md carries the note with version cites; validator clean.

## Heartbeat
tokens: CHANGELOG_PLUGINMECH_VERIFIED, CHANGELOG_PLUGINMECH_EDITED, CHANGELOG_PLUGINMECH_VALIDATED. Terminal: .prism/changelog-plugin-install-mechanics.DONE or .prism/changelog-plugin-install-mechanics.BLOCKED