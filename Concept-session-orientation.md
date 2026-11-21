| | |
|---|---|
| **Kind** | concept |
| **Status** | draft |
| **Describes** | [`HILD/process.md`](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/process.md), [`HILD/scripts/session_context.sh`](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/scripts/session_context.sh) and the [`hild-orient` skill](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/.agents/skills/hild-orient/SKILL.md) on `integration/scope-12` at [`0688ae8`](https://github.com/Motor-Learning-Lab/HILD/tree/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36) (not yet on `main`) |

## What this page is for

An AI agent starts every session knowing nothing about your project's recent history. The **orientation** is the short report that fixes that: where the project stands, what needs you, what changed, what comes next. After reading this page you should be able to explain:

1. why a session begins with an orientation;
2. which of four pieces does what: a hook, a script, a skill and the process;
3. why the hook is optional.

The repository is authoritative; this page summarizes it.

## Why begin with an orientation

The skill gives the purpose: "restore accurate shared context so the researcher can choose what needs attention" ([L10-L12](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/.agents/skills/hild-orient/SKILL.md#L10-L12)). Chat memory does not survive between sessions, so the process keeps state in files and says the agent reads the plan at the start of every session ([process L462-L491](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/process.md#L462-L491)). The orientation is how that stored state reaches you in a form you can act on. It also checks for gaps: completed work the journal does not mention, and wiki edits not yet published ([skill L15](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/.agents/skills/hild-orient/SKILL.md#L15)).

## Four pieces, one job each

The process separates three kinds of helper tool and says tooling "does not create new rules" ([L408-L420](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/process.md#L408-L420)). Its own worked example is exactly this case ([L422-L428](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/process.md#L422-L428)): "The script supplies facts; the skill supplies steps; this document supplies the governing rules."

| Piece | What it is | Job here |
|---|---|---|
| **Hook** | A setting in an agent's configuration: when an event happens, run a command | When a session starts, run the script and put its output in the agent's context |
| **Script** | [`session_context.sh`](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/scripts/session_context.sh), a shell program | Gather the facts |
| **Skill** | [`hild-orient`](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/.agents/skills/hild-orient/SKILL.md), written instructions for the agent | Turn the facts into a short report |
| **Process** | [`HILD/process.md`](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/process.md) | Govern: what the report must serve, when the agent may proceed |

*Example.* Claude Code starts a session. The hook runs the script, which prints the branch, plan, latest journal entry, open PRs and so on. The agent follows the skill and tells you: "Two PRs await your review; the plan's next step is X; the journal is missing Tuesday's work."

### The script: gathering facts

The collector prints these sections, in order:

- the current branch and `git status` ([L14-L17](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/scripts/session_context.sh#L14-L17));
- the plan, `HILD/plan.md` ([L19-L21](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/scripts/session_context.sh#L19-L21));
- the latest journal entry, and commits since the journal was last touched ([L23-L35](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/scripts/session_context.sh#L23-L35));
- open pull requests and open issues, if the `gh` command is installed ([L37-L50](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/scripts/session_context.sh#L37-L50));
- if a local `wiki/` clone exists: its last changes, anything unpushed, and the output of `wiki_status.py` ([L52-L64](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/scripts/session_context.sh#L52-L64)).

It is built to tolerate failure: "a missing tool or no network must never break the start of a session" ([L2-L4](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/scripts/session_context.sh#L2-L4)). Concretely, it exits quietly outside a Git repository ([L6-L7](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/scripts/session_context.sh#L6-L7)), gives each GitHub call a 10-second timeout and prints "(could not reach GitHub)" on failure ([L39-L48](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/scripts/session_context.sh#L39-L48)), and always ends with `exit 0` ([L65](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/scripts/session_context.sh#L65)). It does not fetch or change the wiki clone ([L54-L55](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/scripts/session_context.sh#L54-L55)).

### The skill: presenting

The skill asks for about fifteen lines, leading with what needs the human: **Needs you**, **Where we are**, **Since last time**, **Understanding debt**, **Next** ([L16-L24](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/.agents/skills/hild-orient/SKILL.md#L16-L24)). In ordinary supervised work the agent then waits for your reply before starting unapproved nontrivial work ([L25-L28](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/.agents/skills/hild-orient/SKILL.md#L25-L28)). It also warns: "A hook firing is not evidence that orientation was delivered or understood" ([L30](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/.agents/skills/hild-orient/SKILL.md#L30)).

## What "automatic" means

The process lists the orientation as happening at the "Start of every session (automatic)" ([L271](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/process.md#L271)). **Automatic** means the orientation happens by default when a session opens, **without you having to ask for it**. If your first message asks for something else, the orientation is brief and your request is then handled. It does not mean that one particular mechanism is required ([L274-L279](https://github.com/Motor-Learning-Lab/HILD/blob/81d43ad/HILD/process.md#L274-L279), added by [PR #25](https://github.com/Motor-Learning-Lab/HILD/pull/25)).

There are two ways to make it happen by default:

- **A session-start hook**, in agents that support one. The agent runs the collector script when the session opens, and the facts are already in front of it.
- **A standing instruction**, in `AGENTS.md` or an equivalent file the agent always reads. It tells the agent to orient at the start of a session. The agent then gathers the facts itself, following the skill.

Either way the orientation is automatic. That is the sense in which the hook is optional: it is one way to make orientation automatic, not a precondition for it.

## Without a hook

The skill calls the hook and the collector "helpful reference mechanisms, not prerequisites" ([L10-L12](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/.agents/skills/hild-orient/SKILL.md#L10-L12)). Without a hook it tells the agent to read the plan, journal, Git history, issues, PRs and wiki status itself, and not to assume the script exists ([L14](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/.agents/skills/hild-orient/SKILL.md#L14)). The agent setup page says the same: "No HILD procedure requires a hook to function; the hook only reduces the work of gathering facts" ([agent-setup L52-L54](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/agent-setup.md#L52-L54)). If there is no working hook, you open a chat and explicitly request `hild-orient`.

Under [decision 0007](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/decisions/0007-process-vs-reference-implementation.md), this is the usual pattern: the outcome (shared context at session start) is required; the hook is one way to get it. See [[Concept-hild-in-brief]].

## What is known per agent

Only what [`agent-setup.md`](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/agent-setup.md) and the templates say:

| Agent | Hook template | What the files say |
|---|---|---|
| Claude Code | [`claude-settings.json`](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/templates/claude-settings.json) | A `SessionStart` hook for `startup\|resume\|clear` runs the script with a 40-second timeout ([L3-L14](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/templates/claude-settings.json#L3-L14)). Two further reminders concern context compaction ([L15-L34](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/templates/claude-settings.json#L15-L34)). The setup page says to merge it carefully into existing settings ([agent-setup L41-L44](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/agent-setup.md#L41-L44)). |
| Codex | [`codex-hooks.json`](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/templates/codex-hooks.json) | Same shape, run from the Git root ([L4-L14](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/templates/codex-hooks.json#L4-L14)). Needs a trusted project, and Codex may require you to trust the hooks ([agent-setup L37-L40](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/agent-setup.md#L37-L40)). "Not tested in a live Codex session" ([L19](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/agent-setup.md#L19)). |
| Copilot | [`copilot-hooks.json`](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/templates/copilot-hooks.json) | A `sessionStart` command ([L4-L10](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/templates/copilot-hooks.json#L4-L10)). The setup page cites GitHub's documentation as saying hook output may be ignored by the Copilot CLI, so the hook "does not guarantee" an orientation; the skill is the reliable fallback. The template is for Unix shells and native Windows is untested ([agent-setup L45-L50](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/agent-setup.md#L45-L50)). "Not tested in a live Copilot session" ([L20](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/agent-setup.md#L20)). |

The setup page also says that neither installed files nor valid configuration "proves that a real agent has discovered or used the skills" ([L13-L15](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/agent-setup.md#L13-L15)), and asks that **installed**, **discovered**, **executed** and **used by the agent** be recorded separately ([L63-L64](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/agent-setup.md#L63-L64)). Whether a hook ran in a live session is a separate question from whether its JSON is valid.

## Pending change from scope #19 (not decided)

[Scope #19](https://github.com/Motor-Learning-Lab/HILD/issues/19) tested what Claude Code sees, in headless runs on Windows. Two of its findings concern this page:

1. **The wording can override your first request.** The collector's text tells the agent: "When the reviewer sends their first message, begin with an orientation built from this data" ([L9-L11](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/scripts/session_context.sh#L9-L11)). In the issue's [runs](https://github.com/Motor-Learning-Lab/HILD/issues/19#issuecomment-6746746079), with the hook on, a "let's start work" prompt loaded `hild-orient` instead of `hild-scope` in most runs; with the hook removed, the right skill was chosen every time.
2. **It names the skill's file path** (`.agents/skills/hild-orient/SKILL.md`, same lines). In those runs this partly did the job that native skill discovery was meant to do, so the hook confounded the comparison ([confirmation check](https://github.com/Motor-Learning-Lab/HILD/issues/19#issuecomment-6748912826)).

A follow-up change to the wording is proposed in the issue (orient when the first message asks for status, or briefly before handling something else). **It is pending: it needs its own approval and has not been decided or made.** This page describes the script as it stands at the commit above.

## Easy to get wrong

- Assuming the hook ran. The templates are untested in live Codex and Copilot sessions per [agent-setup L19-L20](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/agent-setup.md#L19-L20), and the setup page records no live test of the Claude Code hook either (its Claude row mentions only the symlink, [L21](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/agent-setup.md#L21)).
- Assuming the script's output is the orientation. It is raw facts; the skill and the agent produce the report.
- Assuming the plan and journal are complete. The skill tells the agent to check for missing work rather than trust them ([L15](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/.agents/skills/hild-orient/SKILL.md#L15)).

## Related pages

[[Concept-hild-in-brief]] · [[Concept-durable-state]] · [[Concept-understanding-map]] · [[Concept-symlinks-across-platforms]] · [[Code-session-context]] · [[Code-wiki-status]] · [[Code-agent-hooks-and-templates]] · [[Process-skills-session-cycle]] · [[Process-skills-overview]]
