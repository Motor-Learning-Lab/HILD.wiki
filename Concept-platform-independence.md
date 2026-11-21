| | |
|---|---|
| **Kind** | concept |
| **Status** | draft |
| **Describes** | [PR #11](https://github.com/Motor-Learning-Lab/HILD/pull/11) at [`938b741`](https://github.com/Motor-Learning-Lab/HILD/tree/938b741d1290248d0e8d78e18071e548e0db2664) (unmerged) |

## The idea

HILD runs on Linux, macOS and Windows. Its scripts are run by the researcher,
by agents and by CI, and these may be on different operating systems. A
script that works on one machine can quietly misbehave on another, because
operating systems differ in several independent ways. Each section below
covers one of them:

- what the difference is;
- what HILD does about it, with links to PR #11's head;
- what remains open.

Some of these differences HILD can handle in its own code. Others are set by
the host repository or the researcher's machine. **HILD should not change
those settings on its own authority**; it can only detect them, tolerate
them, or ask.

| Difference | HILD's position | Section |
|---|---|---|
| Path separators | Handled in code | [Paths](#paths) |
| Text encoding | Handled in code | [Text encoding](#text-encoding) |
| Line endings | **Set by the host repository.** HILD can only tolerate them. | [Line endings](#line-endings) |
| Symbolic links | Set by the machine and each clone's Git configuration. HILD detects and asks. | [Symbolic links](#symbolic-links) |
| Shells and commands | Partly handled; partly open | [Shells and commands](#shells-and-commands) |
| Executable permission | Avoided by design | [Executable permission](#executable-permission) |
| Upper and lower case in names | Not handled; low risk | [Upper and lower case](#upper-and-lower-case-in-names) |

## Paths

**The difference.** Linux and macOS write `.agents/skills/hild-scope/SKILL.md`.
Windows writes `.agents\skills\hild-scope\SKILL.md`. Python's `pathlib.Path`
shows a path in the form native to the machine it is running on.

**HILD's rule.** Inside a program, use `Path` and let it work natively. Whenever
a path is **recorded**, write it with `/`. Recording includes storing it in a
file, comparing it with stored text, and expecting another machine to read it.

**An example of the defect this prevents.** The installer writes
`HILD/installation.json`, a record of every installed path and its hash.
Suppose that file stored `.agents\skills\hild-scope\SKILL.md`. A later
`--verify` on Linux (in CI or a Codespace) would look for a file whose
*name* contains backslashes, and would report it missing. The Windows pilot
exposed exactly this kind of mismatch.

| Where | What it does |
|---|---|
| [`build_files()`, L132–139](https://github.com/Motor-Learning-Lab/HILD/blob/938b741d1290248d0e8d78e18071e548e0db2664/HILD/scripts/install_hild.py#L132-L139) | Converts each source path with `.as_posix()` before using it as a key in the record. **This is PR #11's one-line change to that function.** |
| [Link creation, L251–254](https://github.com/Motor-Learning-Lab/HILD/blob/938b741d1290248d0e8d78e18071e548e0db2664/HILD/scripts/install_hild.py#L251-L254) | Builds the link target from parts, so the operating system writes its native form. |
| [Link verification, L300–306](https://github.com/Motor-Learning-Lab/HILD/blob/938b741d1290248d0e8d78e18071e548e0db2664/HILD/scripts/install_hild.py#L300-L306) | On Windows, `readlink()` returns `..\.agents\skills`. The code converts it with `.as_posix()` before comparing it with the recorded `../.agents/skills`. |

**Rule to keep:** never record `str(path)`. Record `path.as_posix()`.

## Text encoding

**The difference.** If a program reads or writes text without naming an
encoding, Python uses the machine's default. On Windows, that default may be
a legacy code page rather than UTF-8. A file containing "—" or "é" can then
be misread or corrupted.

**What HILD does.** It passes `encoding="utf-8"` explicitly, for example in
[`install_hild.py` L292](https://github.com/Motor-Learning-Lab/HILD/blob/938b741d1290248d0e8d78e18071e548e0db2664/HILD/scripts/install_hild.py#L292)
and throughout [`wiki_status.py`](https://github.com/Motor-Learning-Lab/HILD/blob/938b741d1290248d0e8d78e18071e548e0db2664/HILD/scripts/wiki_status.py).

**Rule to keep:** every `read_text` and `write_text` call names `encoding="utf-8"`.

## Line endings

**The difference.** A line ends with `\n` (LF) on Linux and macOS, and
traditionally with `\r\n` (CRLF) on Windows. Two different mechanisms change
line endings without anyone editing the text:

- **Git conversion.** This depends on the repository's `.gitattributes` and on
  each user's `core.autocrlf` setting. Git can convert line endings when
  files are checked out and convert them back when they are committed.
- **Python's text mode.** On Windows, `write_text` writes `\r\n` unless told
  otherwise. This was observed on 2026-11-09: `wiki_status.py --write`
  produced `Status-board.md` with CRLF, and Git converted it to LF on commit.

**This is the host repository's decision, not HILD's.** Repositories legitimately
choose different conventions, and HILD is installed *into* someone else's
repository. Adding or editing `.gitattributes`, or changing a user's Git
settings, would override a project-wide choice that HILD does not own. So HILD
cannot make line endings uniform. It can only make its own tools **tolerate**
whatever the host uses.

**Where this matters in HILD:**

- **Installation hashes.** The installer copies files as exact bytes
  ([L140–141](https://github.com/Motor-Learning-Lab/HILD/blob/938b741d1290248d0e8d78e18071e548e0db2664/HILD/scripts/install_hild.py#L140-L141),
  [L254](https://github.com/Motor-Learning-Lab/HILD/blob/938b741d1290248d0e8d78e18071e548e0db2664/HILD/scripts/install_hild.py#L254))
  and records each file's hash. If Git later converts a file's line endings at
  checkout, its bytes change. `--verify` would then report
  `LOCAL CHANGE (preserved)` even though nobody edited it. This is not a failure,
  but it misleads. **Not yet observed; open.**
- **Files HILD's scripts write.** Examples are the status board and the
  installer's starter plan and journal. Their line endings depend on the
  platform the script runs on.

**Options for later (none adopted):**
1. Ignore line-ending differences when comparing hashes in `--verify`. HILD
   controls this entirely, and it changes no host setting.
2. Write generated text with `newline="\n"` and let the host's Git
   configuration convert it as the host chooses.
3. Offer the host an *optional* `.gitattributes` rule for HILD's own files.
   This would be applied only with the researcher's explicit agreement,
   never by default.

## Symbolic links

**The difference.** Whether a symbolic link survives a Git checkout depends on settings outside the repository: Windows permissions, and each clone's `core.symlinks` setting.

**HILD's position.** HILD no longer creates any symbolic link. Until [PR #26](https://github.com/Motor-Learning-Lab/HILD/pull/26) it made `.claude/skills` a link, which broke on Windows; Claude Code now finds the skills through `AGENTS.md` instead ([[Concept-skill-discovery]]). The installer still refuses to write through a symlinked folder that already exists, as a general safety check.

## Shells and commands

**The difference.** `bash` and `python3` are always available on Linux.
- **`bash` on Windows** comes from Git Bash; it is present wherever Git for
  Windows is installed.
- **`python3` on Windows** may be missing, or may be a Microsoft Store
  shortcut that opens the Store instead of running Python.

**What HILD does.**
- All three agents' session-start hooks call `bash` explicitly. Examples are the
  [Claude hook](https://github.com/Motor-Learning-Lab/HILD/blob/938b741d1290248d0e8d78e18071e548e0db2664/HILD/templates/claude-settings.json)
  and the [Copilot hook](https://github.com/Motor-Learning-Lab/HILD/blob/938b741d1290248d0e8d78e18071e548e0db2664/HILD/templates/copilot-hooks.json).
  So the script does not need to be executable, and it runs the same way everywhere.
- CI calls `python`.

**Open:**
- **`python3` in some places, `python` in others.**
  - [`session_context.sh` L63](https://github.com/Motor-Learning-Lab/HILD/blob/938b741d1290248d0e8d78e18071e548e0db2664/HILD/scripts/session_context.sh#L63)
    calls `python3`, and so do the
    [first-install instructions](https://github.com/Motor-Learning-Lab/HILD/blob/938b741d1290248d0e8d78e18071e548e0db2664/.agents/skills/hild-integrate/first-install.md#L68-L70).
  - On the researcher's machine on 2026-11-09, `python3` resolved to
    `WindowsApps\python3` and worked (Python 3.14.3). That is not guaranteed
    elsewhere.
- **Failures are hidden.** The Claude hook ends with `2>/dev/null || true`.
  If `bash` or the script fails, the session starts with **no** orientation and
  no error message.
- **Codex on Windows.** In the
  [ProbabilisticMachineLearning integration](https://github.com/Motor-Learning-Lab/HILD/issues/4#issuecomment-6660677329),
  the Codex session-start hook did not run. One possible cause is how Windows
  invokes `bash`. This has not been diagnosed.

## Executable permission

**The difference.** Linux and macOS record whether a file may be run as a
program. Windows does not, and on this Windows machine Git's `core.filemode`
is `false`.

**HILD's position.** Avoided by design. The scripts are stored as ordinary,
non-executable files (mode `100644`) and are always run as `bash script.sh`
or `python script.py`. Nothing depends on the executable bit.

## Upper and lower case in names

**The difference.** Linux treats `Home.md` and `home.md` as different files.
Windows and macOS normally treat them as the same file (`core.ignorecase=true`
here).

**HILD's position.** Not handled; low risk. It could matter if two skill
folders or wiki pages ever differed only by case, or if a link used the
wrong case. Such a link would work on Windows and fail on Linux.

## Why we need it

The installation record and the orientation report have to mean the same
thing wherever they are produced and checked. Otherwise the evidence HILD
gives the researcher depends on which machine produced it.

## Sources

- [PR #11](https://github.com/Motor-Learning-Lab/HILD/pull/11) and the [Windows pilot findings](https://github.com/Motor-Learning-Lab/HILD/issues/4#issuecomment-6253200260).
- Python: [`PurePath.as_posix()`](https://docs.python.org/3/library/pathlib.html#pathlib.PurePath.as_posix), [text encoding](https://docs.python.org/3/library/io.html#text-encoding).
- Git: [`gitattributes` — end-of-line conversion](https://git-scm.com/docs/gitattributes#_end_of_line_conversion), [`core.autocrlf`](https://git-scm.com/docs/git-config#Documentation/git-config.txt-coreautocrlf), [`core.fileMode`](https://git-scm.com/docs/git-config#Documentation/git-config.txt-corefileMode), [`core.ignoreCase`](https://git-scm.com/docs/git-config#Documentation/git-config.txt-coreignoreCase).
- Related: [[Concept-skill-discovery]], [[Concept-first-time-installation]].
