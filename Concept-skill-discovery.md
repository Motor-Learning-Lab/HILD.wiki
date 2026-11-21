| | |
|---|---|
| **Kind** | concept |
| **Status** | understood |
| **Describes** | `integration/scope-12` at [`1ba9e05`](https://github.com/Motor-Learning-Lab/HILD/tree/1ba9e05) (not yet on `main`), after [PR #26](https://github.com/Motor-Learning-Lab/HILD/pull/26) |

## The idea

HILD keeps **one** copy of its skills, in `.agents/skills/hild-*/SKILL.md`. Each agent has to find them there.

- **Codex and Copilot** read `.agents/skills/` directly.
- **Claude Code** loads native skills only from `.claude/skills/`, and loads other files only when `CLAUDE.md` imports them with an `@path` line. So HILD points Claude Code at the skills through `AGENTS.md`:
  - the installer writes a `CLAUDE.md` containing the line `@AGENTS.md`, so `AGENTS.md` is loaded into every Claude session ([install_hild.py L153-L157](https://github.com/Motor-Learning-Lab/HILD/blob/1ba9e05/HILD/scripts/install_hild.py#L153-L157));
  - `AGENTS.md` contains a **skills index**: one line per skill, with its path and its description, copied from the skill's own frontmatter when HILD is installed ([L104-L116](https://github.com/Motor-Learning-Lab/HILD/blob/1ba9e05/HILD/scripts/install_hild.py#L104-L116), [L139-L150](https://github.com/Motor-Learning-Lab/HILD/blob/1ba9e05/HILD/scripts/install_hild.py#L139-L150));
  - when a request fits a description, Claude reads that skill's file and follows it.

The arrangement is [decision 0009](https://github.com/Motor-Learning-Lab/HILD/blob/1ba9e05/HILD/decisions/0009-claude-skills-via-agents-md.md), merged with PR #26.

## What `--verify` checks

After installation, `install_hild.py --verify` fails if `CLAUDE.md` lacks the `@AGENTS.md` line (when Claude Code was selected), if `AGENTS.md` lists no skills, or if a listed skill file is missing ([L301-L313](https://github.com/Motor-Learning-Lab/HILD/blob/1ba9e05/HILD/scripts/install_hild.py#L301-L313)).

## What this gives up

Claude Code no longer treats HILD's skills as *native* skills: their descriptions are not loaded separately, and `/hild-scope` is not expanded by Claude Code itself. In [scope #19's runs](https://github.com/Motor-Learning-Lab/HILD/issues/19#issuecomment-6746746079), `/hild-scope` still worked: "It is not expanded as a native command there, but Claude saw the skill's name and read the file." In those runs the index chose the right skill at least as often as native skills did. A researcher who wants native skills can add a `.claude/skills` link themselves; HILD neither creates nor checks it.

## Why not a symlink (history)

Until PR #26 the installer made `.claude/skills` a symbolic link to `../.agents/skills`. Git stores such a link as a small entry; on a clone or checkout with `core.symlinks=false` (the Git for Windows default), it writes a plain text file instead, and Claude Code silently sees no skills. The [2026-10-28 Windows trial](https://github.com/Motor-Learning-Lab/HILD/issues/12#issuecomment-7070037492) hit exactly this after a successful install. PR #11 made the installer refuse unsafe settings, but that left HILD policing each clone's Git configuration. [Scope #19](https://github.com/Motor-Learning-Lab/HILD/issues/19) then showed the index works as well without any link, so PR #26 removed the link and the checks.

## Easy to get wrong

- **The index is a snapshot.** It is written when HILD is installed. A skill added later is not in the index unless someone adds its line, and `--verify` only checks that the listed skills exist, not that every skill is listed. This repository's own `AGENTS.md` has a hand-written index with the same risk.
- **`CLAUDE.md` must import, not link.** A Markdown link `[AGENTS.md](AGENTS.md)` loads nothing; only the `@AGENTS.md` line does.
- **Session-start hooks can steer skill choice.** In scope #19 the hook's wording made Claude load the orientation skill even when asked to start work. The wording was changed in PR #26; see [[Concept-session-orientation]].

## Not yet tested

- A live, interactive onboarding with this arrangement. That is the [scope #12](https://github.com/Motor-Learning-Lab/HILD/issues/12) onboarding test.
- Codex and Copilot finding the skills in a live session.

## Related pages

[[Concept-first-time-installation]] · [[Concept-session-orientation]] · [[Concept-platform-independence]] · [[Resource-skill-authoring-guidance]]
