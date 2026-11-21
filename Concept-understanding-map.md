| | |
|---|---|
| **Kind** | concept |
| **Status** | needs-review |
| **Describes** | [`HILD/process.md`](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/process.md) on `integration/scope-12` at [`0688ae8`](https://github.com/Motor-Learning-Lab/HILD/tree/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36) (not yet on `main`) |

## Why this page exists

HILD's aim is that you, the reviewer, stay on top of the project: what is being built, why, how it works, and what you understand less well ([L5](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/process.md#L5)). The **understanding map** is the tool for the last part. It is a set of pages that records what *you* currently understand, so that gaps are visible rather than hidden behind a stream of merged code.

After reading this page you should be able to explain:

1. why the map can never overrule the repository;
2. what each page status means and who may set it;
3. what "stale" means, and what the Status board shows.

This page summarizes the process; it is not the rule. The rule is in `process.md`, and each claim below links to the lines it comes from.

## Requirement versus reference implementation

HILD separates what it *requires* from how this repository *does* it ([L7-L37](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/process.md#L7-L37), and [decision 0007](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/decisions/0007-process-vs-reference-implementation.md#L9-L19)).

- **Required outcome:** "Researcher-confirmed understanding". The agent may propose explanations and flag uncertainty, but only the researcher determines their current understanding, including withdrawing an earlier confirmation ([L27-L29](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/process.md#L27-L29)). The process adds that an agent's draft, a status checker or a past confirmation cannot certify present understanding ([L308-L312](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/process.md#L308-L312)).
- **Reference implementation:** a separate GitHub wiki, cloned into a git-ignored `wiki/` folder ([L314](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/process.md#L314)). The same passage says this arrangement is "not yet configured here" and that support for other locations is an unresolved design choice. Everything below about page names, the Status board and pushing describes that wiki arrangement.

## The map is never authoritative

The process says the map "may restate and summarize what the repo says, in the reviewer's terms", but "the repo is the source" ([L316-L317](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/process.md#L316-L317)). If the two drift apart, the process treats that as a signal to slow down and check that you are still on top of the work, and that real progress is being made rather than only code being produced ([L317-L319](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/process.md#L317-L319)).

Concrete example: a code page says "the installer refuses to run when X". If the installer script now does something else, the script is right and the page is wrong. The mismatch is also a prompt to ask whether the page was re-read after the code changed.

The "where each thing lives" table lists the map as the home for "what the reviewer understands", and nothing else ([L393](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/process.md#L393)).

## Page kinds

A page's name starts with its kind, for example `Code-environment` or `Concept-kalman-filter` ([L321-L322](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/process.md#L321-L322)). The process defines five kinds ([L324-L330](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/process.md#L324-L330)):

| Kind | What it holds |
|---|---|
| `code` | One load-bearing module or finished notebook: what it does, how and why, how it fits, invariants and pitfalls. It records the files it covers and the `main` commit it describes. |
| `concept` | An idea the code relies on. |
| `process` | How we work and how the tooling works. |
| `guide` | A reading path through several pages. |
| `resource` | A background source and why it matters here. |

New kinds are added only when a real page needs one ([L332](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/process.md#L332)). Every page starts with a small header table giving Kind and Status; code pages also give `Covers` (the files) and `As of` (a commit on `main`), per the [code-page template](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/templates/wiki-code-page.md#L1-L10).

## Statuses and who sets them

The process lists seven ([L334-L344](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/process.md#L334-L344)).

| Status | Set by | Meaning |
|---|---|---|
| `not-written` | nobody | No page exists yet, but a page or PR links to or proposes it. |
| `stub` | agent | A placeholder, still to be written. |
| `draft` | agent | Written by the agent; you have not confirmed it. |
| `understood` | reviewer only | You currently confirm it; you may withdraw this later. |
| `needs-revision` | either | You read it and it did not do its job, or the agent knows it falls short. The agent owes a rewrite. |
| `needs-review` | either | Merged on the fast track, or you are no longer sure. |
| `stale` | script | The code changed materially since the commit the page describes. |

Points worth holding on to:

- `not-written` is the only status never written on a page, because there is no page ([L346-L348](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/process.md#L346-L348)).
- **`needs-revision` and `needs-review` point in opposite directions.** The first says the *page* must change; the second says *you* must read it again ([L350-L351](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/process.md#L350-L351)).
  - Example: you read a page, find it unclear, and mark it `needs-revision`; the agent rewrites it. Separately, a fast-track change merges without a full explanation; the related pages become `needs-review`, meaning you owe them a read. This applies to any page whose subject the change alters, even one you had marked `understood`: approving a PR does not by itself mean a page is understood (clarified by the researcher on 2026-11-21; see [scope #22](https://github.com/Motor-Learning-Lab/HILD/issues/22)) ([L301-L303](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/process.md#L301-L303)).
- If you retract an earlier `understood`, the page status is updated, normally to `needs-review` or `needs-revision`, rather than treating the old status as authoritative ([L356-L360](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/process.md#L356-L360)).

## Who writes, and when the wiki is pushed

- **Who writes:** the agent drafts pages; you edit them, in the browser or through the agent ([L356-L357](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/process.md#L356-L357)).
- **No pull requests:** the wiki has none, so its history is its record. With a git-backed map, the agent pulls before touching it, to pick up your browser edits, and commits and pushes straight after every change. Nothing is left uncommitted in the local clone ([L367-L369](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/process.md#L367-L369)).
- **Pages are part of each explanation:** every PR explanation lists the relevant and proposed wiki pages. A concept page you need in order to follow a change is written *before* review; code pages are written after the merge, because they record a `main` commit ([L258-L265](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/process.md#L258-L265)).

## Staleness and the Status board

**What the process says.** A script compares the commit each code page describes with `main`; pages whose code changed materially become `stale`, and an issue is opened to review them, "once the corresponding tooling is installed" ([L362-L364](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/process.md#L362-L364)). Only code pages record `main` commits; journals and explanations may link to branch commits ([L364-L365](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/process.md#L364-L365)). A generated *Status board* lists existing pages by status, plus the `not-written` pages some page links to ([L353-L354](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/process.md#L353-L354)).

**What the reference script does** ([`wiki_status.py`](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/scripts/wiki_status.py#L1-L24)):

- It reads each page's header table, only the rows before the first heading ([L42-L57](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/scripts/wiki_status.py#L42-L57)).
- For `code` pages it counts lines added plus deleted in the covered files between `As of` and `origin/main` ([L76-L84](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/scripts/wiki_status.py#L76-L84)). The default threshold is 10 lines ([L258-L262](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/scripts/wiki_status.py#L258-L262)).
- A page is stale if more lines changed than the threshold, or a covered file no longer exists, unless the page is a `stub` ([L125-L140](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/scripts/wiki_status.py#L125-L140)).
- A page is `not-written` when another page (including `Home`) links to it with a double-bracket wiki link but no such file exists ([L145-L161](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/scripts/wiki_status.py#L145-L161)).
- With `--write` it sets stale pages to `stale` and regenerates `Status-board.md`; it never commits or pushes ([L277-L287](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/scripts/wiki_status.py#L277-L287), [L20-L21](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/scripts/wiki_status.py#L20-L21)). The board has one table per status, then `not-written`, then pages with problems ([L176-L216](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/scripts/wiki_status.py#L176-L216)).

The board is only as current as the last time the script was run.

**No issue is opened automatically.** The process says "an issue is opened" for stale pages ([L362-L364](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/process.md#L362-L364)), but no tool does this. The researcher decided on 2026-11-21 that, for now, the `stale` status is the signal: agents and the researcher search for it, and the Status board lists it. Automatic surfacing is future work, and the process text is being corrected under [scope #22](https://github.com/Motor-Learning-Lab/HILD/issues/22).

## Easy to get wrong

- **`draft` is the agent's claim, not yours.** Only you can set `understood` ([L341](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/process.md#L341)).
- **A `stale` flag replaces the previous status.** The script overwrites the Status row ([L164-L173](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/scripts/wiki_status.py#L164-L173), [L281-L284](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/scripts/wiki_status.py#L281-L284)), so a page that was `understood` shows only `stale` afterwards. The earlier value then survives only in the wiki's git history. The process does not say how a page leaves `stale`.
- **"Stale" is a size test, not a meaning test.** A ten-line change can be irrelevant to the page, and a small change can invalidate it. The count prompts a look; it is not a verdict.
- **`As of` must be a `main` commit**, not a temporary PR branch ([template](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/templates/wiki-code-page.md#L8-L10)). Pages that describe unmerged work (like this one) therefore cannot use the staleness check as designed, which is why concept pages here name their source commit in the `Describes` row instead.

## Known inconsistency

- The process's skill table still calls the understanding-map skill `understood` ([L443](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/process.md#L443)); its folder is [`hild-understood`](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/.agents/skills/hild-understood/SKILL.md). This is an old name, noted in the [scope #18 audit](https://github.com/Motor-Learning-Lab/HILD/issues/18#issuecomment-7066427222) for correction.

## Related pages

[[Concept-hild-in-brief]], [[Concept-durable-state]], [[Concept-review-and-acceptance]], [[Code-wiki-status]], [[Process-skills-session-cycle]], [[Guide-hild-in-an-hour]]
