# Stage contract: Claude Code skill background frontmatter + plugin validate bin warning -> griot-agent-architect (bucket A)
Sources: https://code.claude.com/docs/en/changelog (2.1.337 2026-12-04: skill Run in background, background: false frontmatter; 2.1.336 2026-12-03: claude plugin validate warns on bin/ files, --strict fails)

## Inputs
- Working: skills/griot-agent-architect/SKILL.md and its references/ and bundled validator, in C:\Users\digit\GriotApps\Prism
- Reference (via code-intel): references/cowork-compatibility.md, existing Skills frontmatter table row

## Decisions (locked)
- Route through /prism:griot-agent-architect, run from the Prism repo, run its bundled validator. Name is griot-agent-architect, never cl-plugin-structure.
- Read the skill from the Prism repo, not the marketplace mirror or cloud snapshot.
- Add in place, never strip existing content. Add: skill frontmatter key background (false keeps the skill in the conversation; skills otherwise offer Run in background) and the claude plugin validate bin/ warning with --strict failing on it, tied to the existing bin/ row.
- Verify both facts against the primary docs today before writing.
- Mirror sync to the marketplace is out of scope here; note it as a follow-up.

## Process
1. Verify facts via web-search-researcher (skills frontmatter reference, plugin validate docs).
2. Edit the Skills frontmatter guidance and bin/ row in SKILL.md/references.
3. Check the bundled validator: does it know the background key? Extend if it flags it as unknown.
4. Run the validator on the Prism plugin; confirm no new bin/ warning applies (plugin-root bin/ only; apps/prism-cli/bin is not a plugin bin).
5. Commit on a branch, no push without Gavin.

## Success criteria
- SKILL.md documents both items with changelog version cites; validator exits clean on Prism.

## Heartbeat
tokens: CHANGELOG_SKILLBG_VERIFIED, CHANGELOG_SKILLBG_EDITED, CHANGELOG_SKILLBG_VALIDATED. Terminal: .prism/changelog-skill-background-frontmatter.DONE or .prism/changelog-skill-background-frontmatter.BLOCKED