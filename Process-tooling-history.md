| | |
|---|---|
| **Kind** | process |
| **Status** | draft |
| **Describes** | [`HILD/process.md` L438-L472 at `5b599eb`](https://github.com/Motor-Learning-Lab/HILD/blob/5b599eb00df03451fcb01c9f160b051666e72a8d/HILD/process.md#L438-L472), moved here by [decision 0012](https://github.com/Motor-Learning-Lab/HILD/blob/main/HILD/decisions/0012-process-spine-and-topic-files.md) |

## What this page is for

Worked examples of how HILD's tooling fits together, and where it came from. This text was in the process's *How the tooling works* section. It explains rather than rules, so [scope #33](https://github.com/Motor-Learning-Lab/HILD/issues/33) moved it here unchanged. The rules about skills, scripts and hooks stay in the [process](https://github.com/Motor-Learning-Lab/HILD/blob/main/HILD/process.md#how-the-tooling-works).

**Concrete example — starting a session.** In the original project, Claude
Code starts a session and runs `session_context.sh`. That script collects
the current branch, plan, latest journal, recent commits, open issues and
pull requests, and wiki status. Claude then follows the orientation skill (`hild-orient`, originally `orient`):
it explains what needs human attention, what changed, and what to do next.
The script supplies facts; the skill supplies steps; this document supplies
the governing rules.

**Concrete example — checking understanding.** Code pages in the original
project's wiki record which files they explain and the `main` commit they
describe. The `wiki_status.py` script compares those files with current
code and flags pages that may be outdated. The `hild-digest` and `hild-understood`
skills (originally `digest` and `understood`) tell the agent how to report or follow up; only the reviewer can
confirm a page as `understood`.

| Procedure in the original project | Purpose |
|---|---|
| `hild-orient` (originally `orient`) | Present a session-start status and questions for the reviewer |
| `hild-scope` (originally `scope`) | Prepare an agreed scope before nontrivial development |
| `hild-explain` | Prepare a layered PR explanation for human review |
| `hild-journal` | Record milestones and refresh the plan |
| `hild-understood` (originally `understood`) | Draft or revise an understanding-map page |
| `hild-digest` | Review repository hygiene and understanding debt |
| `hild-integrate` | Inspect existing repositories and propose adoption; later install after explicit approval and support reconciliation |

**Origin and verification:** HILD's initial tools were developed in
[MotorAdpatationSBI](https://github.com/opherdonchin/MotorAdpatationSBI/tree/main/.github/skills),
including its [Claude Code hooks](https://github.com/opherdonchin/MotorAdpatationSBI/blob/main/.claude/settings.json).
The original project tested the orientation collector and compaction commands,
but not live compaction. Some agents cannot expose the same startup data; a
skill's presence does not establish that the agent discovered or followed it.
The current state of an individual installation belongs in its
[plan](https://github.com/Motor-Learning-Lab/HILD/blob/main/HILD/plan.md) and installation verification report, not in this reusable
process specification.


## Related pages

[[Concept-session-orientation]] · [[Concept-understanding-map]] · [[Concept-skill-discovery]]
