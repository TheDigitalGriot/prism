# Stage contract: Codex CLI 0.175-0.177 plugin and CLI surface -> griot-plugin-update + griot-agent-architect (bucket A)
Sources: https://learn.chatgpt.com/docs/changelog
- 0.175.0 (2026-12-09): plugin hooks can be declared in plugin.json; codex exec --cloud for scripted Cloud runs; tui.max_conversation_width config key; -c and --config deprecated; codex cloud and codex apply removed.
- 0.177.0 (2026-12-11): /plugins searches installed ChatGPT plugins in Cloud.
- 0.177.1, 0.177.3, 0.177.4: version bumps (0.177.3 also carries the GPT-6.3 Astra default, handled by its own B contract).
Grounding: Prism 535f608 root plugin.json has no hooks key, so declaring hooks there is an option, not a break. griot-plugin-update has no hit for plugin hooks in plugin.json, exec --cloud, /plugins, or the -c deprecation. No Prism script hit for codex cloud or codex apply.

## Inputs
- Working: C:\Users\digit\GriotMeta\digital-griot-skills\griot-plugin-update\SKILL.md (repo copy), section 2C (Codex CLI).
- Reference: C:\Users\digit\GriotApps\Prism\skills\griot-agent-architect (from the Prism repo) and the Codex plugin cache layout described in 2C.

## Decisions (locked)
- Route through /prism:griot-agent-architect device-side from the Prism repo; respect the two axes.
- Add in place only; never strip. Do not re-litigate or ask.
- Plugin hooks in plugin.json is documented as a Codex-side capability with a cross-surface caution (Claude and Cowork read hooks from their own location); do not move Prism hooks.
- A failed signature check on a plugin install stays a hard stop (see the 2026-12-07 plugin-install-mechanics contract).
- Verify each fact against the primary changelog today.

## Process
1. web-search-researcher: confirm each bullet against the live changelog and the Codex docs.
2. Add a short Codex 0.175-0.177 note in 2C (removed commands, -c deprecation, exec --cloud, /plugins, hooks in plugin.json).
3. Grep every Griot script and skill for codex -c, codex cloud and codex apply; list hits in the marker; fix any that remain.
4. Run the architect bundled validator.
5. Commit on a branch; no push without Gavin.

## Success criteria
- Note carries version cites; validator clean; grep reports zero live uses of removed commands; additions only.

## Heartbeat
tokens: CHANGELOG_CODEXPLUG_VERIFIED, CHANGELOG_CODEXPLUG_EDITED, CHANGELOG_CODEXPLUG_VALIDATED. Terminal: .prism/changelog-codex-0175-0177-plugin-surface.DONE or .prism/changelog-codex-0175-0177-plugin-surface.BLOCKED