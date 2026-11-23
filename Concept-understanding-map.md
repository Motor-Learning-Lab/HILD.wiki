| | |
|---|---|
| **Kind** | concept |
| **Status** | needs-review |
| **Describes** | [`HILD/process.md`](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/process.md) §6, the [understanding-map topic](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/process/understanding-map.md) and [`HILD/scripts/wiki_status.py`](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/scripts/wiki_status.py) on `main` at [`52e30f6`](https://github.com/Motor-Learning-Lab/HILD/tree/52e30f6590285e110babafddaf242f0e1624c9fe) |

## Why this page exists

HILD's aim is that you, the researcher, stay on top of the project: what is being built, why, how it works, and "what they understand less well" ([L11-L13](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/process.md#L11-L13)). The **understanding map** is the tool for the last part. It is a set of pages that records what *you* currently understand, so that gaps are visible rather than hidden behind a stream of merged code.

After reading this page you should be able to explain:

1. why the map can never overrule the repository;
2. what each page status means and who may set it;
3. what "stale" means, and what the Status board shows.

This page summarizes the process; it is not the rule. Each claim below links to the lines it comes from.

**Where the rules are.** Who judges understanding, and why the map is never authoritative, are in the process, [§6](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/process.md#L210-L224), which every session reads. Page kinds, statuses and when the wiki is pushed are in the [understanding-map topic file](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/process/understanding-map.md), which the agent reads before changing a page or its status.

## Requirement versus reference implementation

- **Required outcome:** "Researcher-confirmed understanding": "the agent proposes explanations and flags uncertainty, but only the researcher determines their current understanding" ([L23-L25](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/process.md#L23-L25)). You "may withdraw an earlier confirmation at any time, and that current judgment overrides any page status. An agent's draft, a status checker or a past confirmation cannot certify present understanding" ([§6, L212-L215](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/process.md#L212-L215)).
- **Reference implementation:** the repository's separate GitHub wiki, cloned into a git-ignored `wiki/` folder ([topic L10-L11](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/process/understanding-map.md#L10-L11)). An installation must identify where its map lives; support for other locations is an unresolved design choice ([L11-L13](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/process/understanding-map.md#L11-L13)). Everything below about page names, the Status board and pushing describes that wiki arrangement.

## The map is never authoritative

The map "may restate and summarize what the repository says, in the researcher's terms, to make the repository easier to approach; the repository is the source" ([L219-L222](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/process.md#L219-L222)). If the two drift apart, "that is a signal to slow down and check that the researcher is still on top of the work, and that it is making real progress rather than only producing code" ([L222-L224](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/process.md#L222-L224)).

Concrete example: a code page says "the installer refuses to run when X". If the installer script now does something else, the script is right and the page is wrong. The mismatch is also a prompt to ask whether the page was re-read after the code changed.

The process's map of homes lists the understanding map as the home for "what the researcher understands", and nothing else ([§8, L263](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/process.md#L263)).

## Page kinds

A page's name starts with its kind, for example `Code-environment` or `Concept-kalman-filter`, and `Home` and the sidebar group pages by kind ([topic L17-L18](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/process/understanding-map.md#L17-L18)). There are five kinds ([L20-L26](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/process/understanding-map.md#L20-L26)):

| Kind | What it holds |
|---|---|
| `code` | One load-bearing module or finished notebook: what it does, how and why, how it fits, invariants and pitfalls. It records the files it covers and the `main` commit it describes. |
| `concept` | An idea the code relies on, linking code pages to the math. |
| `process` | How we work and how the tooling works. |
| `guide` | A reading path through several pages. |
| `resource` | A background source and why it matters here. |

New kinds are added only when a real page needs one ([L28](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/process/understanding-map.md#L28)). Every page starts with a small header table giving Kind and Status; code pages also give `Covers` (the files) and `As of` (a commit on `main`), per the [code-page template](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/templates/wiki-code-page.md#L1-L6).

## Statuses and who sets them

The topic file lists seven ([L32-L40](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/process/understanding-map.md#L32-L40)).

| Status | Set by | Meaning |
|---|---|---|
| `not-written` | nobody | No page exists yet, but a page or PR links to or proposes it. |
| `stub` | agent | A placeholder, still to be written. |
| `draft` | agent | Written by the agent; you have not confirmed it. |
| `understood` | researcher only | You currently confirm it; you may withdraw this later. |
| `needs-revision` | either | You read it and it did not do its job, or the agent knows it falls short. The agent owes a rewrite. |
| `needs-review` | either | Merged on the fast track, or you are no longer sure. |
| `stale` | script | The code changed materially since the commit the page describes. |

Points worth holding on to:

- `not-written` is the only status never written on a page, because there is no page ([L42-L44](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/process/understanding-map.md#L42-L44)).
- **`needs-revision` and `needs-review` point in opposite directions.** The first says the *page* must change; the second says *you* must read it again ([L46-L47](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/process/understanding-map.md#L46-L47)).
  - Example: you read a page, find it unclear, and mark it `needs-revision`; the agent rewrites it. Separately, a fast-track change merges without a full explanation; the related pages become `needs-review`, meaning you owe them a read.
- **Changed pages need review again.** "When a merged change alters what a page describes, or the page itself is materially edited after the researcher confirmed it, the page becomes `needs-review`, even if it was `understood`" ([L49-L51](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/process/understanding-map.md#L49-L51)). Approving the PR does not by itself mean the page is understood ([process L215-L216](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/process.md#L215-L216)).
  - Example: when [PR #40](https://github.com/Motor-Learning-Lab/HILD/pull/40) rewrote the process, [[Concept-hild-in-brief]] went from `understood` to `needs-review`.
- If you retract an earlier `understood`, the page status is updated, normally to `needs-review` or `needs-revision`, rather than treating the old status as authoritative ([L58-L62](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/process/understanding-map.md#L58-L62)).

## Who writes, and when the wiki is pushed

- **Who writes:** the agent drafts pages; you edit them, in the browser or through the agent ([L58-L59](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/process/understanding-map.md#L58-L59)).
- **No pull requests:** the wiki has none, so its history is its record. With a git-backed map, the agent pulls before touching it, to pick up your browser edits, and commits and pushes straight after every change. Nothing is left uncommitted in the local clone ([L75-L77](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/process/understanding-map.md#L75-L77)).
- **Pages are part of each explanation:** every PR explanation lists the relevant and proposed wiki pages. A concept page you need in order to follow a change is written *before* review; code pages are written after the merge, because they record a `main` commit ([review topic L43-L51](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/process/review.md#L43-L51)).

## Staleness and the Status board

**What the process says.** A script compares the commit each code page describes with `main`; pages whose code changed materially become `stale` ([topic L66-L67](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/process/understanding-map.md#L66-L67)). Code pages record `main` commits; journals and explanations may link to branch commits ([L70-L71](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/process/understanding-map.md#L70-L71)). A generated *Status board* lists existing pages by status, plus the `not-written` pages some page links to ([L53-L54](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/process/understanding-map.md#L53-L54)).

**What the reference script does** ([`wiki_status.py`](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/scripts/wiki_status.py#L1-L24)):

- It reads each page's header table, only the rows before the first heading ([L46-L61](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/scripts/wiki_status.py#L46-L61)).
- For `code` pages it counts lines added plus deleted in the covered files between `As of` and `origin/main` ([L80-L88](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/scripts/wiki_status.py#L80-L88)). The default threshold is 10 lines ([L268-L273](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/scripts/wiki_status.py#L268-L273)).
- A page is stale if more lines changed than the threshold, or a covered file no longer exists, unless the page is a `stub` ([L143-L144](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/scripts/wiki_status.py#L143-L144)).
- A page is `not-written` when another page (including `Home` and the sidebar) links to it with a double-bracket wiki link but no such file exists ([L155-L172](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/scripts/wiki_status.py#L155-L172)).
- With `--write` it sets stale pages to `stale` and regenerates `Status-board.md`; it never commits or pushes ([L20-L21](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/scripts/wiki_status.py#L20-L21), [L288-L298](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/scripts/wiki_status.py#L288-L298)). The board has one table per status, then `not-written`, then pages with problems ([L187-L227](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/scripts/wiki_status.py#L187-L227)).

The board is only as current as the last time the script was run.

**Nothing surfaces stale pages automatically yet.** For now the `stale` status is the signal: agents and you search for it, and the Status board lists it. Automatic surfacing is future work, [#23](https://github.com/Motor-Learning-Lab/HILD/issues/23) ([topic L67-L70](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/process/understanding-map.md#L67-L70)).

## Easy to get wrong

- **`draft` is the agent's claim, not yours.** Only you can set `understood` ([topic L37](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/process/understanding-map.md#L37)).
- **A `stale` flag replaces the previous status.** The script overwrites the Status row ([L175-L184](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/scripts/wiki_status.py#L175-L184), [L292-L295](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/scripts/wiki_status.py#L292-L295)), so a page that was `understood` shows only `stale` afterwards. The earlier value then survives only in the wiki's Git history. The process does not say how a page leaves `stale`.
- **"Stale" is a size test, not a meaning test.** A ten-line change can be irrelevant to the page, and a small change can invalidate it. The count prompts a look; it is not a verdict.
- **Only code pages are checked.** Concept pages like this one have no `As of` row, so the script cannot tell when the process they describe changes. They name their source commit in a `Describes` row instead, and someone has to notice by hand when that source moves on.

## Related pages

[[Concept-hild-in-brief]] · [[Concept-durable-state]] · [[Concept-review-and-acceptance]] · [[Code-wiki-status]] · [[Process-skills-session-cycle]] · [[Guide-hild-in-an-hour]]
