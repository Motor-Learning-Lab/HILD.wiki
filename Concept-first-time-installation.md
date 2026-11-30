| | |
|---|---|
| **Kind** | concept |
| **Status** | understood |
| **Describes** | The [installer](https://github.com/Motor-Learning-Lab/HILD/blob/3bb0942768fab739f1ce912be4ca5dc4ccaa3de1/HILD/scripts/install_hild.py), the [first-install companion](https://github.com/Motor-Learning-Lab/HILD/blob/3bb0942768fab739f1ce912be4ca5dc4ccaa3de1/.agents/skills/hild-integrate/first-install.md) and the [installation topic](https://github.com/Motor-Learning-Lab/HILD/blob/3bb0942768fab739f1ce912be4ca5dc4ccaa3de1/HILD/process/installation.md) on `main` at [`3bb0942`](https://github.com/Motor-Learning-Lab/HILD/tree/3bb0942768fab739f1ce912be4ca5dc4ccaa3de1) |

## The idea

HILD's installer, [`install_hild.py`](https://github.com/Motor-Learning-Lab/HILD/blob/3bb0942768fab739f1ce912be4ca5dc4ccaa3de1/HILD/scripts/install_hild.py), adds HILD to a **new** Git repository. It adds:

- the process, its topic files, templates and scripts;
- one shared copy of the agent skills, with an index of them in `AGENTS.md`;
- startup files for the agents you choose (Claude Code, Codex, Copilot). For Claude Code, this includes a `CLAUDE.md` that loads `AGENTS.md` and the process;
- a starter plan and journal, and a `.gitignore` if there isn't one;
- an **installation record**, `HILD/installation.json`. It gives the HILD commit used and a hash (a fingerprint) of every other installed file.

The code that builds this list is at [L119-L229](https://github.com/Motor-Learning-Lab/HILD/blob/3bb0942768fab739f1ce912be4ca5dc4ccaa3de1/HILD/scripts/install_hild.py#L119-L229). [[Concept-skill-discovery]] explains the skills index.

The installer has three modes:

| Mode | Option | What it does |
|---|---|---|
| Preview | *(none)* | Lists every file it **would** add. Changes nothing. |
| Apply | `--apply` | Writes the files, then runs the same checks as Verify. |
| Verify | `--verify` | Checks an existing installation against its record. Changes nothing. |

**The script never asks for permission. The agent does.** A script cannot tell whether you agreed to something, so the steps where you decide are in the agent's instructions, the [first-install companion](https://github.com/Motor-Learning-Lab/HILD/blob/3bb0942768fab739f1ce912be4ca5dc4ccaa3de1/.agents/skills/hild-integrate/first-install.md). The script's job is **safety**: it refuses to overwrite anything. It does not commit, push or merge, and it changes nothing on GitHub.

After reading this page, you should be able to explain:

1. which steps need your decision, and what the script checks by itself;
2. what is left behind if something goes wrong;
3. why the chat that installed HILD is not yet ready to work under it, and what your three choices are.

## Who decides each step

| Step | Who decides | What enforces it |
|---|---|---|
| Approve the scope issue, with the approval recorded on it | You | Agent instructions ([L7-L10](https://github.com/Motor-Learning-Lab/HILD/blob/3bb0942768fab739f1ce912be4ca5dc4ccaa3de1/.agents/skills/hild-integrate/first-install.md#L7-L10)) |
| Preview the files | No decision needed; this is the default | Code ([L368-L374](https://github.com/Motor-Learning-Lab/HILD/blob/3bb0942768fab739f1ce912be4ca5dc4ccaa3de1/HILD/scripts/install_hild.py#L368-L374)) |
| Agree to that exact preview **and** allow `--apply` | You | Agent instructions ([L46-L52](https://github.com/Motor-Learning-Lab/HILD/blob/3bb0942768fab739f1ce912be4ca5dc4ccaa3de1/.agents/skills/hild-integrate/first-install.md#L46-L52)) |
| Commit, push and open a draft PR | The agent, within the approved scope | Agent instructions ([L65-L66](https://github.com/Motor-Learning-Lab/HILD/blob/3bb0942768fab739f1ce912be4ca5dc4ccaa3de1/.agents/skills/hild-integrate/first-install.md#L65-L66)) |
| Change GitHub's merge settings before the first merge | You, unless the approved scope already includes the change | Agent instructions ([L79-L95](https://github.com/Motor-Learning-Lab/HILD/blob/3bb0942768fab739f1ce912be4ca5dc4ccaa3de1/.agents/skills/hild-integrate/first-install.md#L79-L95)) |
| Choose how to continue after installation | You | Agent instructions ([L96-L124](https://github.com/Motor-Learning-Lab/HILD/blob/3bb0942768fab739f1ce912be4ca5dc4ccaa3de1/.agents/skills/hild-integrate/first-install.md#L96-L124)) |
| Merge | You | The process; the script never merges |

**Choosing an option is not permission to write files.** In a pilot, the agent asked two questions together: which option, and whether it could run `--apply`. The researcher answered only the first, and the agent treated that as permission. The companion now says it is not ([L49-L52](https://github.com/Motor-Learning-Lab/HILD/blob/3bb0942768fab739f1ce912be4ca5dc4ccaa3de1/.agents/skills/hild-integrate/first-install.md#L49-L52)).

## If something goes wrong

1. **Existing files are not overwritten.**
   - The target must have no uncommitted or untracked changes. The only tracked files it may contain are a README, a license and `.gitignore` ([L74-L88](https://github.com/Motor-Learning-Lab/HILD/blob/3bb0942768fab739f1ce912be4ca5dc4ccaa3de1/HILD/scripts/install_hild.py#L74-L88)).
   - The HILD copy being installed must have no uncommitted changes either, so that the recorded commit is accurate ([L92-L99](https://github.com/Motor-Learning-Lab/HILD/blob/3bb0942768fab739f1ce912be4ca5dc4ccaa3de1/HILD/scripts/install_hild.py#L92-L99)).
   - The installer stops if any file it would add already exists, or if a linked folder could send files somewhere else ([L232-L243](https://github.com/Motor-Learning-Lab/HILD/blob/3bb0942768fab739f1ce912be4ca5dc4ccaa3de1/HILD/scripts/install_hild.py#L232-L243)).
   - It keeps an existing `.gitignore`. If that file does not ignore `wiki/`, the installer stops and explains what to add ([L175-L188](https://github.com/Motor-Learning-Lab/HILD/blob/3bb0942768fab739f1ce912be4ca5dc4ccaa3de1/HILD/scripts/install_hild.py#L175-L188)).
2. **If writing fails, the installer tries to remove what it added** ([L261-L266](https://github.com/Motor-Learning-Lab/HILD/blob/3bb0942768fab739f1ce912be4ca5dc4ccaa3de1/HILD/scripts/install_hild.py#L261-L266)). **There is a known bug:** if writing stops partway through a file, that file can be left behind and the installer can crash ([#54](https://github.com/Motor-Learning-Lab/HILD/issues/54)). Run `git status` and look for leftover files. It does not show empty folders or ignored files.
3. **If the checks fail after all the files are written, the files stay** so that you can look at them, and the installer says so ([L377-L384](https://github.com/Motor-Learning-Lab/HILD/blob/3bb0942768fab739f1ce912be4ca5dc4ccaa3de1/HILD/scripts/install_hild.py#L377-L384)). Nothing has been committed.

Running `--apply` again is not a way to repair or upgrade HILD. A partly configured repository needs a new assessment and scope ([L126-L129](https://github.com/Motor-Learning-Lab/HILD/blob/3bb0942768fab739f1ce912be4ca5dc4ccaa3de1/.agents/skills/hild-integrate/first-install.md#L126-L129)).

## What the checks show

`--verify` compares the installed files with the record ([L292-L345](https://github.com/Motor-Learning-Lab/HILD/blob/3bb0942768fab739f1ce912be4ca5dc4ccaa3de1/HILD/scripts/install_hild.py#L292-L345)):

| What it finds | Result |
|---|---|
| A recorded file is missing | Fails |
| `CLAUDE.md` does not load `AGENTS.md` or the process (Claude Code only) | Fails |
| `AGENTS.md` has no skills index, or a skill it lists is missing | Fails |
| A selected agent's startup file is not valid JSON | Fails |
| A local link is broken in an **unchanged** installed document. Templates are not checked | Fails |
| A file has changed since installation | Reported as `LOCAL CHANGE (preserved)`. This is not a failure by itself, because local changes are allowed. |

After these checks, it prints a `NOT TESTED` line ([L344](https://github.com/Motor-Learning-Lab/HILD/blob/3bb0942768fab739f1ce912be4ca5dc4ccaa3de1/HILD/scripts/install_hild.py#L344)). Passing does **not** show that an agent finds the skills, that hooks run, that onboarding works, or that the GitHub settings or wiki are right. Those need a real session or a separate check.

## GitHub's merge settings

Before the first merge, the agent reads GitHub's merge settings and compares them with HILD's rules. If they differ, it proposes a change. It makes the change only with your agreement, or if the approved scope already includes it. It then reads the settings back and records the old and new values ([L79-L92](https://github.com/Motor-Learning-Lab/HILD/blob/3bb0942768fab739f1ce912be4ca5dc4ccaa3de1/.agents/skills/hild-integrate/first-install.md#L79-L92)).

Without admin access, it says so. It asks you to choose **Squash and merge** and paste the PR description as the commit message ([L93-L95](https://github.com/Motor-Learning-Lab/HILD/blob/3bb0942768fab739f1ce912be4ca5dc4ccaa3de1/.agents/skills/hild-integrate/first-install.md#L93-L95)). [Decision 0011](https://github.com/Motor-Learning-Lab/HILD/blob/main/HILD/decisions/0011-host-merge-settings.md) gives the reasons. The 2026-11-22 test showed why this step is needed ([#28](https://github.com/Motor-Learning-Lab/HILD/issues/28)). **The step has not been tested live.**

**This is due to change.** Scope #16's [approved amendment](https://github.com/Motor-Learning-Lab/HILD/issues/16#issuecomment-7273459652) will make the settings depend on the project and have the agent explain what GitHub can enforce. Scope [#49](https://github.com/Motor-Learning-Lab/HILD/issues/49) will make installation ask which work HILD should not cover. Neither has been implemented.

## When installation ends

**The chat that installed HILD is not yet ready to work under it,** because it started before the project's HILD instructions were there ([topic, L43-L48](https://github.com/Motor-Learning-Lab/HILD/blob/3bb0942768fab739f1ce912be4ca5dc4ccaa3de1/HILD/process/installation.md#L43-L48)). After a successful `--apply`, the script prints a reminder ([L385-L391](https://github.com/Motor-Learning-Lab/HILD/blob/3bb0942768fab739f1ce912be4ca5dc4ccaa3de1/HILD/scripts/install_hild.py#L385-L391)). After the last installation step, the agent reports what was done and what is still open, says the chat is not ready, offers three choices and stops. This happens even if the PR has not been reviewed or merged ([L96-L124](https://github.com/Motor-Learning-Lab/HILD/blob/3bb0942768fab739f1ce912be4ca5dc4ccaa3de1/.agents/skills/hild-integrate/first-install.md#L96-L124)).

| Your choice | What it means |
|---|---|
| **Start a new chat** (recommended) | Open it in the new repository, on a checkout that has the installed files. Until the PR is merged, use its branch. The new chat is set up to load the instructions and orient you. If it doesn't, ask for `hild-orient` and report the problem. |
| **Read the guidance in this chat** | Before doing anything else, the agent reads `AGENTS.md` and `HILD/process.md`, then follows them. Startup files and hooks may still be inactive. |
| **Continue as is** | The agent does not read the guidance first, so don't expect its work to follow HILD reliably. This approves no work, scope or PR, and HILD's stopping points still apply. |

## What has been tested

- **2026-11-22:** a live installation with Claude Code on Windows worked, before the current ending was added ([results](https://github.com/Motor-Learning-Lab/HILD/issues/12#issuecomment-7071278845)).
- **2026-11-30:** the new ending was tested in three automated Claude Code runs on Linux, one for each choice. Each time, the agent said the chat was not ready, offered the choices and stopped. In a comparison run with the old instructions, it never said so ([results and limits](https://github.com/Motor-Learning-Lab/HILD/issues/45#issuecomment-7272686715)).
  - **What happened after the choice is weaker evidence for the two same-chat options.** The test script restarted Claude Code to send the choice, so HILD's startup hook ran. An open chat might behave differently.
  - One run of each choice does not show that the behavior is reliable. These runs skipped the push, PR and merge settings.
- **Not tested:** the new ending in an interactive chat or on Windows, and installation or startup in a live Codex or Copilot session ([current evidence](https://github.com/Motor-Learning-Lab/HILD/blob/3bb0942768fab739f1ce912be4ca5dc4ccaa3de1/HILD/agent-setup.md#L17-L21)).

## Why we need it

HILD's promise is that you stay in control. Installation is when an agent first adds HILD to your project. You need to see what will change and decide whether to allow it, know what is left if it fails, and know when an agent is ready to work under HILD.

## Where it appears

- [PR #7](https://github.com/Motor-Learning-Lab/HILD/pull/7): the original installer.
- [PR #11](https://github.com/Motor-Learning-Lab/HILD/pull/11): fixes for Windows, permission steps and checks.
- [PR #26](https://github.com/Motor-Learning-Lab/HILD/pull/26): replaced the Claude Code skills link with the index in `AGENTS.md`.
- [PR #31](https://github.com/Motor-Learning-Lab/HILD/pull/31): added the merge-settings step.
- [PR #40](https://github.com/Motor-Learning-Lab/HILD/pull/40): split the process into `process.md` and topic files; new Claude Code installations load `process.md` at startup.
- [PR #51](https://github.com/Motor-Learning-Lab/HILD/pull/51): added the current ending ([scope #45](https://github.com/Motor-Learning-Lab/HILD/issues/45)).
- Related pages: [[Concept-skill-discovery]], [[Concept-session-orientation]], [[Concept-scope-agreements]] and [[Concept-platform-independence]], which explains why the record always uses `/` in paths.

## Sources

- The [installer](https://github.com/Motor-Learning-Lab/HILD/blob/3bb0942768fab739f1ce912be4ca5dc4ccaa3de1/HILD/scripts/install_hild.py), [first-install companion](https://github.com/Motor-Learning-Lab/HILD/blob/3bb0942768fab739f1ce912be4ca5dc4ccaa3de1/.agents/skills/hild-integrate/first-install.md), [installation topic](https://github.com/Motor-Learning-Lab/HILD/blob/3bb0942768fab739f1ce912be4ca5dc4ccaa3de1/HILD/process/installation.md) and [agent setup page](https://github.com/Motor-Learning-Lab/HILD/blob/3bb0942768fab739f1ce912be4ca5dc4ccaa3de1/HILD/agent-setup.md), all at `3bb0942`.
- Decisions [0004](https://github.com/Motor-Learning-Lab/HILD/blob/main/HILD/decisions/0004-selectable-agent-integrations.md) (choosing agents; its status is still `Proposed`), [0006](https://github.com/Motor-Learning-Lab/HILD/blob/main/HILD/decisions/0006-scope-issue-approval-gate.md) (scope approval comes first), [0009](https://github.com/Motor-Learning-Lab/HILD/blob/main/HILD/decisions/0009-claude-skills-via-agents-md.md) (how Claude Code finds the skills) and [0011](https://github.com/Motor-Learning-Lab/HILD/blob/main/HILD/decisions/0011-host-merge-settings.md) (merge settings).
- Pilot evidence in [scope #4](https://github.com/Motor-Learning-Lab/HILD/issues/4#issuecomment-6253200260).
