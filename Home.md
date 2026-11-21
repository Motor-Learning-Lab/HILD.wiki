Welcome to the HILD wiki!

This wiki is HILD's **understanding map**. It records, in the reviewer's own
terms, what the reviewer understands about HILD. It is **not** a source of
rules: the [HILD repository](https://github.com/Motor-Learning-Lab/HILD) is
authoritative, especially its [process](https://github.com/Motor-Learning-Lab/HILD/blob/main/HILD/process.md).
When the wiki and the repository disagree, the repository wins, and the
disagreement is a reason to check that the reviewer is still on top of the work.

The agent drafts pages. The reviewer reads them, edits them, and is the only
one who can mark a page `understood`. The [[Status-board]] lists every page by status.

## Concepts

- [[Concept-first-time-installation]]: what the installer adds, who consents to each step, and how to recover when something goes wrong.
- [[Concept-symlinks-across-platforms]]: how the `.claude/skills` link behaves on each platform, and what Claude Code on Windows actually sees.
- [[Concept-platform-independence]]: how HILD copes with differences between operating systems: paths, text encoding, line endings, symbolic links, shells, file permissions and upper or lower case in names.

## Resources

- [[Resource-skill-authoring-guidance]]: what Anthropic, the open Agent Skills specification, OpenAI Codex and GitHub Copilot currently say about writing skills, and what it means for HILD ([scope #18](https://github.com/Motor-Learning-Lab/HILD/issues/18)).

## Page kinds

Each page's name starts with its kind:

| Kind | What it holds |
|---|---|
| `code` | One important module: what it does, how and why, and its pitfalls. Records the `main` commit it describes. |
| `concept` | An idea the code relies on. |
| `process` | How we work, and how the tooling works. |
| `guide` | A reading path through several pages. |
| `resource` | A background source and why it matters here. |

These kinds are defined in the process's *Understanding map* section.
