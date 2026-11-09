| | |
|---|---|
| **Kind** | concept |
| **Status** | draft |
| **Describes** | [PR #11](https://github.com/Motor-Learning-Lab/HILD/pull/11) at [`938b741`](https://github.com/Motor-Learning-Lab/HILD/tree/938b741d1290248d0e8d78e18071e548e0db2664) (unmerged) |

## The idea

HILD's scripts run on Linux, macOS and Windows. The same Python code can
behave differently on each of them in four ways:

1. **Path separators.** Linux and macOS write `.agents/skills/hild-scope/SKILL.md`.
   Windows writes `.agents\skills\hild-scope\SKILL.md`. Python's `pathlib.Path`
   shows a path in the form native to whatever machine it is running on.
2. **Text encoding.** If a program reads or writes text without naming an
   encoding, Python uses the machine's default encoding. On Windows that
   default may be a legacy code page rather than UTF-8.
3. **Line endings.** Windows tools and Git settings can turn `\n` into `\r\n`,
   which changes the file's bytes.
4. **Available commands.** `bash` and `python3` are always present on Linux.
   On Windows, `bash` comes from Git Bash and `python3` may be missing,
   or may be a Microsoft Store shortcut.

HILD's rule is simple. **Inside the program, use `Path` and let it work in the
machine's native form. Whenever a path is *recorded*, write it in POSIX form
with `/`.** Recording includes storing it in a file, comparing it with stored
text, or expecting another machine to read it. HILD also reads and writes text
explicitly as UTF-8, and copies installed files as exact bytes.

**Concrete example: the defect this prevents.** HILD's installer writes
`HILD/installation.json`, a record of every installed path and its hash.
Suppose an installation on Windows stores the key
`.agents\skills\hild-scope\SKILL.md`. Later, `--verify` runs on Linux,
perhaps in CI or a Codespace, and looks for a file whose *name* contains
backslashes. It finds none, so it reports the file missing. The Windows
pilot exposed exactly this kind of mismatch.

## Why we need it

The installation record has to mean the same thing wherever it is checked.
The researcher, the agent and CI may each be on a different operating system.
A record that is valid only on the machine that wrote it would make
verification untrustworthy.

## Where it appears in HILD

All links point to [PR #11](https://github.com/Motor-Learning-Lab/HILD/pull/11)'s head commit.

| Where | What it does |
|---|---|
| [`build_files()`, line 133](https://github.com/Motor-Learning-Lab/HILD/blob/938b741d1290248d0e8d78e18071e548e0db2664/HILD/scripts/install_hild.py#L132-L139) | Converts each source path with `.as_posix()` before using it as a key in the installation record. **This is PR #11's one-line change to that function.** |
| [Link creation, line 252](https://github.com/Motor-Learning-Lab/HILD/blob/938b741d1290248d0e8d78e18071e548e0db2664/HILD/scripts/install_hild.py#L251-L254) | Builds the link target from parts (`Path("..") / ".agents" / "skills"`), so the operating system writes its native form. |
| [Link verification, lines 300–306](https://github.com/Motor-Learning-Lab/HILD/blob/938b741d1290248d0e8d78e18071e548e0db2664/HILD/scripts/install_hild.py#L300-L306) | On Windows, `readlink()` returns `..\.agents\skills`. The code converts the result with `.as_posix()` before comparing it with the recorded `../.agents/skills`. |
| [Exact-byte copies, lines 140–141](https://github.com/Motor-Learning-Lab/HILD/blob/938b741d1290248d0e8d78e18071e548e0db2664/HILD/scripts/install_hild.py#L140-L141) and [line 254](https://github.com/Motor-Learning-Lab/HILD/blob/938b741d1290248d0e8d78e18071e548e0db2664/HILD/scripts/install_hild.py#L254) | Copies files as bytes, so the recorded hash is the hash of exactly what was written. |
| `encoding="utf-8"` in [`install_hild.py`](https://github.com/Motor-Learning-Lab/HILD/blob/938b741d1290248d0e8d78e18071e548e0db2664/HILD/scripts/install_hild.py#L292) and [`wiki_status.py`](https://github.com/Motor-Learning-Lab/HILD/blob/938b741d1290248d0e8d78e18071e548e0db2664/HILD/scripts/wiki_status.py) | Text is read and written as UTF-8 on every platform. |
| [Installation CI matrix](https://github.com/Motor-Learning-Lab/HILD/blob/938b741d1290248d0e8d78e18071e548e0db2664/.github/workflows/hild-install.yml#L15-L17) | Runs the installer tests on both `ubuntu-latest` and `windows-latest`. |
| [Windows-only test](https://github.com/Motor-Learning-Lab/HILD/blob/938b741d1290248d0e8d78e18071e548e0db2664/tests/test_install_hild.py#L329-L330) | Checks on a real Windows runner that the link works and its recorded form is portable. |

Related: [[Concept-symlinks-across-platforms]] covers the one installed item that is a link rather than a file.

## Invariants and pitfalls

- **Never record `str(path)`.** Record `path.as_posix()` or a literal written with `/`.
  Before comparing anything read from the file system with recorded text,
  convert it with `.as_posix()`.
- **Always pass `encoding="utf-8"`** to `read_text` and `write_text`.
- **Line endings are not controlled yet.** This is an open risk, not yet observed.
  The repository has no `.gitattributes`, and Git's `core.autocrlf` can rewrite line
  endings when files are checked out. If that happens to an installed file,
  its bytes no longer match the recorded hash. `--verify` would then report it as
  `LOCAL CHANGE (preserved)` even though nobody edited it. This would not cause
  a failure, but it would mislead.
- **`write_text` changes line endings on Windows.** Without `newline="\n"`,
  Python writes `\r\n` on Windows. This was observed on 2026-11-09:
  `wiki_status.py --write` produced `Status-board.md` with CRLF endings, and Git
  converted them back to LF when committing. The installer is not affected:
  it writes bytes.
- **Commands are not uniform across platforms.** This is also open.
  - [`session_context.sh` line 63](https://github.com/Motor-Learning-Lab/HILD/blob/938b741d1290248d0e8d78e18071e548e0db2664/HILD/scripts/session_context.sh#L63)
    calls `python3`, and the
    [first-install instructions](https://github.com/Motor-Learning-Lab/HILD/blob/938b741d1290248d0e8d78e18071e548e0db2664/.agents/skills/hild-integrate/first-install.md#L68-L70)
    use `python3` too. CI calls `python`.
  - On the researcher's Windows machine on 2026-11-09, `python3` resolved to
    `WindowsApps\python3` and worked (Python 3.14.3). That is not guaranteed
    on another Windows machine.

## Sources

- [PR #11](https://github.com/Motor-Learning-Lab/HILD/pull/11) and the
  [Windows pilot findings in scope #4](https://github.com/Motor-Learning-Lab/HILD/issues/4#issuecomment-6253200260).
- Python documentation: [`pathlib` — `as_posix()`](https://docs.python.org/3/library/pathlib.html#pathlib.PurePath.as_posix)
  and [text encoding](https://docs.python.org/3/library/io.html#text-encoding).
- Git documentation: [`core.autocrlf`](https://git-scm.com/docs/git-config#Documentation/git-config.txt-coreautocrlf).
