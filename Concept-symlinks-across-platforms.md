| | |
|---|---|
| **Kind** | concept |
| **Status** | draft |
| **Describes** | [PR #11](https://github.com/Motor-Learning-Lab/HILD/pull/11) at [`938b741`](https://github.com/Motor-Learning-Lab/HILD/tree/938b741d1290248d0e8d78e18071e548e0db2664) (unmerged) |

> **Pending change.** [Scope #19](https://github.com/Motor-Learning-Lab/HILD/issues/19) recommends dropping the `.claude/skills` link in favor of an `@AGENTS.md` import plus a skills index; see [the section below](#can-hild-do-without-the-link-scope-19-2026-11-09). The follow-up is proposed as [scope #22](https://github.com/Motor-Learning-Lab/HILD/issues/22); this page will be rewritten when it lands.

## The idea

A **symbolic link** (symlink) is a file-system entry that points to another
location. HILD keeps **one** copy of its agent skills, in `.agents/skills/`.
Codex and Copilot look for skills there. Claude Code looks in `.claude/skills/`.
So that Claude Code finds the same skills without a second copy, the installer
makes `.claude/skills` a link pointing to `../.agents/skills`. Keeping one shared
source is the arrangement in [decision 0004](https://github.com/Motor-Learning-Lab/HILD/blob/main/HILD/decisions/0004-selectable-agent-integrations.md).

**How Git stores a link.** Git does not store a copy of the folder. It stores a
small entry marked "symlink" whose content is the text `../.agents/skills`.
Whenever Git writes that entry to disk (on clone, checkout or branch switch),
it does one of two things, depending on the clone's `core.symlinks` setting:

- `core.symlinks=true`: it creates a real link.
- `core.symlinks=false`: it writes an **ordinary text file** containing the
  text `../.agents/skills`. Claude Code then sees no skills folder at all.

### On Windows, three things must all be true

1. **Windows allows the user to create links.** This requires administrator
   rights or Windows **Developer Mode**. (On the researcher's machine,
   Developer Mode is on.)
2. **Git is told to create links.** The Git for Windows installer leaves
   *Enable symbolic links* unticked by default, which records
   `core.symlinks=false`. (On the researcher's machine on 2026-11-09, both the
   system setting and the HILD checkout's own setting say `false`.)
3. **Claude Code follows the link.** This was observed working on Windows in
   the [second pilot](https://github.com/Motor-Learning-Lab/HILD/issues/4#issuecomment-6253200260).

On Linux and macOS, the first two are true by default.

## What actually happens in each situation

| Situation | What is on disk | Does Claude Code see the HILD skills natively? | Evidence |
|---|---|---|---|
| Linux or macOS, defaults | A real link | Yes | CI on Ubuntu |
| Windows: the installer creates the link (Python can, with Developer Mode) but `core.symlinks=false` | A real link **until Git next rewrites it**. After that, a text file | Yes at first, then **silently no** | The [2026-10-28 trial](https://github.com/opherdonchin/HILD-onboarding-ipad-2026-10/pull/2): installation passed verification, then a later checkout broke the link |
| Windows, `core.symlinks=true`, and Windows allows links | A real link that survives checkouts in this clone | Yes | Second pilot; [Windows CI test](https://github.com/Motor-Learning-Lab/HILD/blob/938b741d1290248d0e8d78e18071e548e0db2664/tests/test_install_hild.py#L329-L330) |
| Windows, `core.symlinks=false`, link already committed | A text file | No. The agent can reach the skills only by reading them as ordinary files, through the pointers in `AGENTS.md` | [ProbabilisticMachineLearning integration](https://github.com/Motor-Learning-Lab/HILD/issues/4#issuecomment-6660677329); **this HILD repository itself** (below) |
| Windows, `core.symlinks=true` but Windows does not allow links | Unknown | Unknown | **Not tested** |

**Live example.** HILD's own repository has no `.claude/skills` entry at all.
It was not set up with the installer. In a Claude Code session on Windows on
2026-11-09, the `hild-*` skills did not appear among Claude's native skills.
The agent read them as files instead.

## Why the installer *checks* rather than *solves*

HILD cannot make links work on Windows from inside the repository. Both
deciding settings live outside it: Windows permissions belong to the machine,
and `core.symlinks` belongs to each clone's Git configuration. Changing either
one silently would be an unapproved external side effect.

So [PR #11](https://github.com/Motor-Learning-Lab/HILD/pull/11) turns a *silent
later failure* into an *immediate, explained refusal*:

- **Before writing anything:** if Claude is selected and the clone is not safe
  (`core.symlinks=false`, or unset on Windows), the
  [check](https://github.com/Motor-Learning-Lab/HILD/blob/938b741d1290248d0e8d78e18071e548e0db2664/HILD/scripts/install_hild.py#L73-L94)
  makes the preview and `--apply` [stop](https://github.com/Motor-Learning-Lab/HILD/blob/938b741d1290248d0e8d78e18071e548e0db2664/HILD/scripts/install_hild.py#L358-L361).
  It tells the human which command would fix it.
- **When verifying later:** `--verify` reports the same risk
  ([lines 294–297](https://github.com/Motor-Learning-Lab/HILD/blob/938b741d1290248d0e8d78e18071e548e0db2664/HILD/scripts/install_hild.py#L294-L297))
  even if the link currently still works, because it will break on the next checkout.
- **The agent's instructions:** the
  [first-install companion](https://github.com/Motor-Learning-Lab/HILD/blob/938b741d1290248d0e8d78e18071e548e0db2664/.agents/skills/hild-integrate/first-install.md#L32-L50)
  tells the agent to explain the risk and to change the setting only with
  the researcher's permission.

## Invariants and pitfalls

- **The setting belongs to one clone.** `git config --local core.symlinks true`
  fixes only the clone it is run in. A *new* clone on the same Windows machine
  starts from the system default, `false`, unless you either:
  - clone with `git clone -c core.symlinks=true …`, or
  - set the option globally.

  The installer's message mentions only `--local`, and `--verify` checks only the
  clone it runs in. **Open question:** should HILD's guidance recommend the
  machine-wide setting, or at least warn about new clones?
- **An initial `--verify` pass does not prove the link will last.** Only a fresh
  checkout or clone shows whether it survives. The
  [regression test](https://github.com/Motor-Learning-Lab/HILD/blob/938b741d1290248d0e8d78e18071e548e0db2664/tests/test_install_hild.py#L128)
  reproduces this failure.
- **When the link is broken, a fallback remains.** `AGENTS.md` and `CLAUDE.md` point to the
  process, so an agent can still *read* the skills. They are just not
  offered as native skills.
- **Alternatives not evaluated:**
  - copying the skills into `.claude/skills` (a second copy that can drift out of date);
  - Windows directory junctions (Git does not record them).

## Can HILD do without the link? (scope #19, 2026-11-09)

[Scope #19](https://github.com/Motor-Learning-Lab/HILD/issues/19) tested this.

**What the documentation says.** Claude Code finds *native* skills only in
`.claude/skills/`. There is no documented way to point it at `.agents/skills/`
([findings](https://github.com/Motor-Learning-Lab/HILD/issues/19#issuecomment-6740283682)).
Without the link, Claude can still follow written instructions that say where
the skill files are.

**What happened in practice.** In 52 headless runs on Windows, written
instructions worked as well as native skills or better
([results](https://github.com/Motor-Learning-Lab/HILD/issues/19#issuecomment-6746746079)).
The best setup had no link at all:
- `CLAUDE.md` contains `@AGENTS.md`, which loads `AGENTS.md` into every session;
- `AGENTS.md` contains a short index naming each skill, when to use it, and its file.

Claude read the right skill every time, `/hild-scope` still worked, and no
run acted before agreeing a scope.

**Confirmed with the hook off.** HILD's session-start hook also points Claude at
a skill file, which could have done part of the link's job. A
[check with the hook removed](https://github.com/Motor-Learning-Lab/HILD/issues/19#issuecomment-6748912826)
found no difference: with or without the link, Claude picked the right skill
first in all 12 runs. The recommendation is to **drop the link** in a follow-up
change. Interactive and multi-turn sessions were not tested.

**The hook also misdirected Claude.** Its instruction to begin every session
with an orientation made Claude load the orientation skill even when asked to
start new work. Its wording should be fixed in the same follow-up.

**A defect found along the way.** The installer's `CLAUDE.md` links to
`AGENTS.md` with an ordinary Markdown link. Claude Code does not load a file
through such a link, and it does not read `AGENTS.md` by itself when a
`CLAUDE.md` exists. So in installed repositories, Claude may never see the
project instructions.

## Sources

- Git documentation: [`core.symlinks`](https://git-scm.com/docs/git-config#Documentation/git-config.txt-coresymlinks);
  Git for Windows: [Symbolic Links](https://github.com/git-for-windows/git/wiki/Symbolic-Links).
- Evidence: the [second pilot](https://github.com/Motor-Learning-Lab/HILD/issues/4#issuecomment-6253200260),
  the [2026-10-28 trial](https://github.com/opherdonchin/HILD-onboarding-ipad-2026-10/pull/2),
  and the [ProbabilisticMachineLearning integration](https://github.com/Motor-Learning-Lab/HILD/issues/4#issuecomment-6660677329).
- Related: [[Concept-platform-independence]].
