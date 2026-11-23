| | |
|---|---|
| **Kind** | concept |
| **Status** | draft |
| **Describes** | [`HILD/process.md`](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/process.md) §5, the [installation topic](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/process/installation.md), [`HILD/scripts/session_context.sh`](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/scripts/session_context.sh) and the [`hild-orient` skill](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/.agents/skills/hild-orient/SKILL.md) on `main` at [`52e30f6`](https://github.com/Motor-Learning-Lab/HILD/tree/52e30f6590285e110babafddaf242f0e1624c9fe) |

## What this page is for

An AI agent starts every session knowing nothing about your project's recent history. The **orientation** is the short report that fixes that: where the project stands, what needs you, what changed, what comes next. After reading this page you should be able to explain:

1. why a session begins with an orientation;
2. which of four pieces does what: a hook, a script, a skill and the process;
3. why the hook is optional.

The repository is authoritative; this page summarizes it.

## Why begin with an orientation

Chat memory does not survive between sessions, so the process keeps state in files ([§5, L171-L173](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/process.md#L171-L173)). It then says: "**At the start of a session,** read this file, the plan and the latest journal entry. **Orientation** follows by default, without the researcher having to ask: a short account of where the project stands, what changed, what needs the researcher's attention and what to do next" ([L203-L206](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/process.md#L203-L206)). The orientation is how stored state reaches you in a form you can act on.

The skill gives the purpose: "restore accurate shared context so the researcher can choose what needs attention" ([L10-L11](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/.agents/skills/hild-orient/SKILL.md#L10-L11)). It also checks for gaps: completed work the journal does not mention, and wiki edits not yet published ([L15](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/.agents/skills/hild-orient/SKILL.md#L15)). The process backs this up: if the last session's work is missing from the journal, the agent fills it in from Git history "before anything else" ([L182-L183](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/process.md#L182-L183)).

## Four pieces, one job each

The process separates three kinds of helper tool and says "tools help carry out the process; none creates rules" ([§8, L266-L269](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/process.md#L266-L269)). Orientation uses all three, under the process.

| Piece | What it is | Job here |
|---|---|---|
| **Hook** | A setting in an agent's configuration: when an event happens, run a command | When a session starts, run the script and put its output in the agent's context |
| **Script** | [`session_context.sh`](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/scripts/session_context.sh), a shell program | Gather the facts |
| **Skill** | [`hild-orient`](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/.agents/skills/hild-orient/SKILL.md), written instructions for the agent | Turn the facts into a short report |
| **Process** | [`HILD/process.md`](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/process.md) | Say what the orientation is for and that it happens by default |

*Example.* Claude Code starts a session. The hook runs the script, which prints the branch, plan, latest journal entry, open PRs and so on. The agent follows the skill and tells you: "Two PRs await your review; the plan's next step is X; the journal is missing Tuesday's work."

### The script: gathering facts

The collector prints these sections, in order:

- an instruction to the agent about how to use the data ([L9-L13](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/scripts/session_context.sh#L9-L13));
- the current branch and `git status` ([L16-L19](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/scripts/session_context.sh#L16-L19));
- the plan, `HILD/plan.md` ([L21-L23](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/scripts/session_context.sh#L21-L23));
- the latest journal entry, and commits since the journal was last touched ([L25-L37](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/scripts/session_context.sh#L25-L37));
- open pull requests and open issues, if the `gh` command is installed ([L39-L52](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/scripts/session_context.sh#L39-L52));
- if a local `wiki/` clone exists: anything unpushed, its last changes, and the output of `wiki_status.py` ([L54-L66](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/scripts/session_context.sh#L54-L66)).

It is built to tolerate failure: "a missing tool or no network must never break the start of a session" ([L3-L4](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/scripts/session_context.sh#L3-L4)). It exits quietly outside a Git repository ([L6-L7](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/scripts/session_context.sh#L6-L7)), gives each GitHub call a 10-second timeout and prints "(could not reach GitHub)" on failure ([L41-L50](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/scripts/session_context.sh#L41-L50)), and always ends with `exit 0` ([L67](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/scripts/session_context.sh#L67)). It does not fetch or change the wiki clone ([L56-L57](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/scripts/session_context.sh#L56-L57)), so the wiki status it reports may be behind your browser edits.

### The skill: presenting

The skill asks for about fifteen lines, leading with what needs you: **Needs you**, **Where we are**, **Since last time**, **Understanding debt**, **Next** ([L16-L24](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/.agents/skills/hild-orient/SKILL.md#L16-L24)). In ordinary supervised work the agent then waits for your reply before starting unapproved nontrivial work ([L25-L28](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/.agents/skills/hild-orient/SKILL.md#L25-L28)); the process states the same rule ([L100-L101](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/process.md#L100-L101)). The skill also warns: "A hook firing is not evidence that orientation was delivered or understood" ([L30](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/.agents/skills/hild-orient/SKILL.md#L30)).

## What "by default" means

The orientation happens **without you having to ask for it** ([process L204-L205](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/process.md#L204-L205)). "If the researcher's first message asks for something else, the orientation is brief and the request is then handled" ([L206-L208](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/process.md#L206-L208)). It does not require one particular mechanism. The [installation topic](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/process/installation.md) says how it is achieved ([L35-L41](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/process/installation.md#L35-L41)):

- **A session-start hook**, in agents that support one. The agent runs the collector script when the session opens, and the facts are already in front of it.
- **A standing instruction** in the host's agent instructions, which the agent always reads. The agent then gathers the facts itself, following the skill.

"The hook is a convenience, not a precondition" ([L40-L41](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/process/installation.md#L40-L41)).

*Example.* In this repository, `CLAUDE.md` imports `AGENTS.md` and `HILD/process.md`, so Claude Code reads the "at the start of a session" rule every time, with or without a hook.

## Without a hook

The skill calls the hook and the collector "helpful reference mechanisms, not prerequisites" ([L11-L12](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/.agents/skills/hild-orient/SKILL.md#L11-L12)). Without a hook it tells the agent to read the plan, journal, Git history, issues, PRs and wiki status itself, and not to assume the script has run or exists ([L14](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/.agents/skills/hild-orient/SKILL.md#L14)). The agent-setup page says the same: "**No HILD procedure requires a hook to function**; the hook only reduces the work of gathering facts" ([agent-setup L54-L56](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/agent-setup.md#L54-L56)).

Under [decision 0007](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/decisions/0007-process-vs-reference-implementation.md), this is the usual pattern: the outcome (shared context at session start) is required; the hook is one way to get it. See [[Concept-hild-in-brief]].

## What is known per agent

Only what [`agent-setup.md`](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/agent-setup.md) and the templates say:

| Agent | Hook template | What the files say |
|---|---|---|
| Claude Code | [`claude-settings.json`](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/templates/claude-settings.json) | A `SessionStart` hook for `startup\|resume\|clear` runs the script with a 40-second timeout ([L3-L14](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/templates/claude-settings.json#L3-L14)). Two further reminders concern context compaction ([L15-L34](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/templates/claude-settings.json#L15-L34)). The setup page says to merge it carefully into existing settings, never overwrite them ([agent-setup L43-L46](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/agent-setup.md#L43-L46)). |
| Codex | [`codex-hooks.json`](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/templates/codex-hooks.json) | Same shape, run from the Git root ([L4-L24](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/templates/codex-hooks.json#L4-L24)). Needs a trusted project, and Codex may require you to trust the hooks ([agent-setup L39-L42](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/agent-setup.md#L39-L42)). "Not tested in a live Codex session" ([L19](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/agent-setup.md#L19)). |
| Copilot | [`copilot-hooks.json`](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/templates/copilot-hooks.json) | A `sessionStart` command ([L4-L11](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/templates/copilot-hooks.json#L4-L11)). The setup page cites GitHub's documentation as saying hook output may be ignored by the Copilot CLI, so the hook "**does not guarantee**" an orientation; the skill is the reliable fallback. The template is for Unix shells and native Windows is untested ([agent-setup L47-L52](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/agent-setup.md#L47-L52)). "Not tested in a live Copilot session" ([L20](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/agent-setup.md#L20)). |

The setup page also says that neither installed files nor valid configuration "proves that a real agent has discovered or used the skills" ([L14-L15](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/agent-setup.md#L14-L15)), and asks that **installed**, **discovered**, **executed** and **used by the agent** be recorded separately ([L65-L67](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/agent-setup.md#L65-L67)). Whether a hook ran in a live session is a separate question from whether its JSON is valid.

## History: the hook no longer replaces your request

[Scope #19](https://github.com/Motor-Learning-Lab/HILD/issues/19) found that the script's old wording, "When the reviewer sends their first message, begin with an orientation built from this data", made Claude load `hild-orient` even when the first message asked to start work ([runs](https://github.com/Motor-Learning-Lab/HILD/issues/19#issuecomment-6746746079), [confirmation check](https://github.com/Motor-Learning-Lab/HILD/issues/19#issuecomment-6748912826)). [PR #26](https://github.com/Motor-Learning-Lab/HILD/pull/26) changed it to: orient from this data, but "If that message asks for something other than status, keep the orientation brief and then handle the request; do not let the orientation replace it" ([L10-L13](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/scripts/session_context.sh#L10-L13)). This matches the process's definition. The script still says "reviewer" where the process now says "researcher".

## Easy to get wrong

- Assuming the hook ran. The Codex and Copilot templates are untested in live sessions ([agent-setup L19-L20](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/agent-setup.md#L19-L20)).
- Assuming the script's output is the orientation. It is raw facts; the skill and the agent produce the report.
- Assuming the plan and journal are complete. The skill tells the agent to check for missing work rather than trust them ([L15](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/.agents/skills/hild-orient/SKILL.md#L15)).

## Related pages

[[Concept-hild-in-brief]] · [[Concept-durable-state]] · [[Concept-understanding-map]] · [[Concept-skill-discovery]] · [[Code-session-context]] · [[Code-wiki-status]] · [[Code-agent-hooks-and-templates]] · [[Process-skills-session-cycle]] · [[Process-skills-overview]]
