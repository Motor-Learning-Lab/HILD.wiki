| | |
|---|---|
| **Kind** | concept |
| **Status** | draft |
| **Describes** | [PR #11](https://github.com/Motor-Learning-Lab/HILD/pull/11) at [`938b741`](https://github.com/Motor-Learning-Lab/HILD/tree/938b741d1290248d0e8d78e18071e548e0db2664) (merged to `main` with [PR #30](https://github.com/Motor-Learning-Lab/HILD/pull/30)) |

> **Changed since this commit.** [PR #26](https://github.com/Motor-Learning-Lab/HILD/pull/26) removed the `.claude/skills` link and the installer's refusal over Git symlink settings; Claude Code now finds the skills through `AGENTS.md` ([[Concept-skill-discovery]]). The consent steps and safety checks below are otherwise unchanged, but the line links point at the older commit. Both changes are on `main` since [`9f48e17`](https://github.com/Motor-Learning-Lab/HILD/commit/9f48e17fe7b7e4209b22461d869e61518d4e4c5e). A live installation following these steps was tested on 2026-11-22 ([results](https://github.com/Motor-Learning-Lab/HILD/issues/12#issuecomment-7071278845)); it showed that installation does not raise GitHub's merge settings ([#28](https://github.com/Motor-Learning-Lab/HILD/issues/28)). [PR #31](https://github.com/Motor-Learning-Lab/HILD/pull/31) (`main` at [`4499344`](https://github.com/Motor-Learning-Lab/HILD/commit/4499344c59c7aa1e41e5598b81a437e0ee1156d1)) added a step to the companion: before the first merge, the agent reads the settings, proposes any change as an external change, applies it only with the researcher's agreement and reads it back ([*Merge settings, before the first merge*](https://github.com/Motor-Learning-Lab/HILD/blob/4499344c59c7aa1e41e5598b81a437e0ee1156d1/.agents/skills/hild-integrate/first-install.md#L98-L117); [decision 0011](https://github.com/Motor-Learning-Lab/HILD/blob/main/HILD/decisions/0011-host-merge-settings.md)). The installer itself still never touches GitHub. This step is not yet tested live.

## The idea

HILD's installer, [`install_hild.py`](https://github.com/Motor-Learning-Lab/HILD/blob/938b741d1290248d0e8d78e18071e548e0db2664/HILD/scripts/install_hild.py),
adds HILD to a **brand-new** Git repository. It adds:

- the process and its templates;
- the shared agent skills;
- configuration for the agents you select (Claude, Codex, Copilot);
- a starter plan and journal;
- an **installation record**, `HILD/installation.json`, saying which HILD
  commit was used and what every installed file looked like (its hash).

The installer runs in three modes:

| Mode | Command flag | What it does |
|---|---|---|
| Preview | *(none)* | Lists every path it **would** add. Writes nothing. |
| Apply | `--apply` | Writes the files, then runs a verification. |
| Verify | `--verify` | Checks an existing installation against its record. Writes nothing. |

**The script does not ask anyone for permission. The agent does.** That split
is the key to the whole design. A script cannot tell whether a person agreed to
something, so every *consent* step lives in the agent's instructions, in the
[first-install companion](https://github.com/Motor-Learning-Lab/HILD/blob/938b741d1290248d0e8d78e18071e548e0db2664/.agents/skills/hild-integrate/first-install.md).
The script supplies *safety*: it cannot damage anything that already exists.

## Consent: who decides each step, and what enforces it

| Step | Who decides | Enforced by |
|---|---|---|
| Approve the actual scope issue | Researcher, recorded on the issue | Agent instructions only ([L1–9](https://github.com/Motor-Learning-Lab/HILD/blob/938b741d1290248d0e8d78e18071e548e0db2664/.agents/skills/hild-integrate/first-install.md#L1-L9), [L54–58](https://github.com/Motor-Learning-Lab/HILD/blob/938b741d1290248d0e8d78e18071e548e0db2664/.agents/skills/hild-integrate/first-install.md#L54-L58)) |
| See what would be installed | Nobody needs to decide: preview is the default | Code ([L362–368](https://github.com/Motor-Learning-Lab/HILD/blob/938b741d1290248d0e8d78e18071e548e0db2664/HILD/scripts/install_hild.py#L362-L368)) |
| Run `--apply` | Researcher, as a **separate** permission from choosing an approach | Agent instructions only ([L76–81](https://github.com/Motor-Learning-Lab/HILD/blob/938b741d1290248d0e8d78e18071e548e0db2664/.agents/skills/hild-integrate/first-install.md#L76-L81)) |
| Commit, push, open a draft PR | Agent, within the approved scope | Process |
| Change GitHub's merge settings (added in PR #31) | Researcher, as an external change | Agent instructions only |
| Merge | Researcher only | Process |

A pitfall seen in a pilot: the agent asked two questions together, "which
option?" and "may I run `--apply`?". The researcher answered only the first,
and the agent treated that answer as permission to write. The companion now
says that an answer naming only the option is **not** permission to write.

## Recoverability: what happens when something goes wrong

1. **Nothing that already exists can be damaged.**
   - The installer accepts only a clean repository containing nothing beyond
     README, LICENSE and `.gitignore`
     ([`ensure_new_repo`, L97–111](https://github.com/Motor-Learning-Lab/HILD/blob/938b741d1290248d0e8d78e18071e548e0db2664/HILD/scripts/install_hild.py#L97-L111)).
   - It refuses to write over any path, or through a symlinked folder
     ([`check_collisions`, L224–235](https://github.com/Motor-Learning-Lab/HILD/blob/938b741d1290248d0e8d78e18071e548e0db2664/HILD/scripts/install_hild.py#L224-L235)).
2. **If writing fails partway, the new files are removed.** The installer deletes
   every file and folder it had created
   ([`apply_plan`, L256–261](https://github.com/Motor-Learning-Lab/HILD/blob/938b741d1290248d0e8d78e18071e548e0db2664/HILD/scripts/install_hild.py#L256-L261)).
3. **If verification fails after writing, the files stay.** They are left so
   you can look at them, and the script says so
   ([L371–378](https://github.com/Motor-Learning-Lab/HILD/blob/938b741d1290248d0e8d78e18071e548e0db2664/HILD/scripts/install_hild.py#L371-L378)).
   Undoing this is easy: the repository was clean and nothing has been
   committed, so `git status` lists exactly the new files.

## What verification does and does not show

`--verify` ([L287–335](https://github.com/Motor-Learning-Lab/HILD/blob/938b741d1290248d0e8d78e18071e548e0db2664/HILD/scripts/install_hild.py#L287-L335))
checks the installed files against the record:

| Finding | What it means |
|---|---|
| A file is missing | Verification fails. |
| The Claude link is wrong or unsafe | Verification fails. |
| A local link in an installed document is broken | Verification fails. |
| A file has changed since installation | Reported as `LOCAL CHANGE (preserved)`. This is not a failure: local edits are legitimate. |

It always ends with a `NOT TESTED` line. Passing verification does **not**
show any of the following:
- that an agent actually discovers the skills or runs the hooks;
- that the link survives the next checkout;
- that onboarding works.

Only a supervised live session can show those things.

## Why we need it

HILD's promise is that the researcher keeps control. Installation is the
first time an agent changes their repository, so each change needs its own
clear permission, and any failure needs a safe way back.

## Where it appears

- [PR #7](https://github.com/Motor-Learning-Lab/HILD/pull/7): the original installer.
- [PR #11](https://github.com/Motor-Learning-Lab/HILD/pull/11): the Windows, consent and verification corrections.
- [Decision 0004](https://github.com/Motor-Learning-Lab/HILD/blob/main/HILD/decisions/0004-selectable-agent-integrations.md): one shared skills source, with an adapter for each agent you select.
- [Decision 0006](https://github.com/Motor-Learning-Lab/HILD/blob/main/HILD/decisions/0006-scope-issue-approval-gate.md): the scope issue must be approved before installation starts.
- [[Concept-platform-independence]]: why the record uses `/` paths everywhere.

## Sources

- The [first-install companion](https://github.com/Motor-Learning-Lab/HILD/blob/938b741d1290248d0e8d78e18071e548e0db2664/.agents/skills/hild-integrate/first-install.md) and the [installer](https://github.com/Motor-Learning-Lab/HILD/blob/938b741d1290248d0e8d78e18071e548e0db2664/HILD/scripts/install_hild.py), both at PR #11's head.
- Pilot evidence in [scope #4](https://github.com/Motor-Learning-Lab/HILD/issues/4#issuecomment-6253200260).
