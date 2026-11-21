| | |
|---|---|
| **Kind** | concept |
| **Status** | draft |
| **Describes** | [`HILD/process.md`](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/process.md) on `integration/scope-12` at [`0688ae8`](https://github.com/Motor-Learning-Lab/HILD/tree/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36) (not yet on `main`) |

## The idea

When an agent finishes a change, HILD asks two separate things of the
researcher: *understand it* to a depth that suits the change, and then *decide
whether to accept it*. This page covers both halves: the **explanation** the
agent writes so the researcher can understand the change, and the four **review
tracks** that set how deep the review goes.

The process puts the principle first: producing work is not accepting it. The
researcher decides whether to accept every change, even a trivial one, and
review depth does not replace that decision
([L277-L282](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/process.md#L277-L282)). This is the third of HILD's five
outcomes, "meaningful review", including that "the agent never accepts or merges
on the researcher's behalf" ([L21-L24](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/process.md#L21-L24); see
[[Concept-hild-in-brief]]).

**Requirement versus reference implementation.** HILD requires inspectable
change and human acceptance. The pull request (PR), its description, a draft
PR and a squash merge are the *reference implementation*
([L31-L37](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/process.md#L31-L37), [L90-L97](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/process.md#L90-L97)).
A **draft PR** is a GitHub pull request marked as not ready to merge; a
**squash merge** collapses the branch into a single commit on `main`.

## Part 1: the explanation

The agent writes the PR description as an *explanation* of the change as it
now stands ([L112-L115](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/process.md#L112-L115)). The process lists the
rules for it under *Presentations*. Their purpose is that each explanation is a
real check of the reviewer's understanding rather than a request for an OK
([L206-L207](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/process.md#L206-L207)). In plain terms:

- **Write for someone who does not know HILD's jargon.** Name who acts and what
  they do, define terms when first used, give concrete examples, and separate
  working capabilities from proposals and untested behavior
  ([L209-L213](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/process.md#L209-L213)).
- **Purpose first**, then **two or three things you should understand**
  afterwards ([L215-L218](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/process.md#L215-L218)). If the change cannot
  be tied to a goal, the explanation should say so: a warning sign.
- **Layers.** A plain-language summary first, then the important parts,
  evidence and consequences. Sections with nothing to say are omitted
  ([L219-L224](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/process.md#L219-L224)). The default layout is the
  [PR explanation template](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/templates/pr-explanation.md): Purpose,
  What you should understand, Summary, Walkthrough, Evidence, Consequences,
  Wiki pages, Review track ([L4-L67](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/templates/pr-explanation.md#L4-L67)).
- **Links everywhere.** Every claim about code links to exact lines with a
  permalink (a link tied to one commit, so it never moves); every other
  reference is a link too
  ([L225-L234](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/process.md#L225-L234)).
- **Load-bearing versus boilerplate.** The walkthrough labels code as "read
  this" or "skim" ([L235-L236](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/process.md#L235-L236),
  [template L24-L30](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/templates/pr-explanation.md#L24-L30)).
- **One sitting, one method.** The current limit is about fifteen minutes of
  explanation; if a change needs more, it is split. A method the reviewer has not
  seen before comes with background (a concept wiki page) and a check against a
  result the reviewer already trusts. The researcher may adjust the limit
  ([L237-L242](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/process.md#L237-L242)).
- **"I don't get it" is always a good answer.** It means the explanation or code
  needs work, never that the reviewer failed
  ([L243-L244](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/process.md#L243-L244)).
- **Rewrite in place.** After review the explanation is rewritten to match the
  current change, not patched. What changed in response to review is recorded at
  the very end, in a dated *Changes after review* section
  ([L252-L256](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/process.md#L252-L256),
  [template L69-L73](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/templates/pr-explanation.md#L69-L73)).
- **Wiki pages are part of the explanation.** A *Wiki pages* section lists
  *relevant pages* (existing ones the change relies on, with their status) and
  *proposed pages*. A concept page the reviewer needs is written before review
  ([L258-L265](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/process.md#L258-L265); see [[Concept-understanding-map]]).

If independent work left provisional choices, the template has an optional
*Deferred human decisions* section
([L56-L61](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/templates/pr-explanation.md#L56-L61); see
[[Concept-scope-agreements]]).

## Part 2: the four tracks

The agent gives the actual PR link and the current explanation and asks for
review. The PR description proposes a track; the researcher chooses, and may
choose another ([L284-L290](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/process.md#L284-L290)). A draft PR, or a
status link sent without a request, is not human review.

| Track | For | Review expected |
|---|---|---|
| **Trivial** | Typos, plain wording changes, pinned dependency bumps, `explore_` notebooks | Brief inspection; no formal explain-back |
| **Read** | Documentation, process text, decision records | Read the change and raise questions |
| **Full** | Code and changes whose behavior is not evident from text | Explain back what changed and why; the agent checks that against actual behavior |
| **Fast** | Code, when immediate detailed review is not worthwhile | Confirm purpose, inputs and outputs, and affected areas |

(Source: [L292-L297](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/process.md#L292-L297).) On **every** track the
researcher accepts and merges; the tracks differ only in review depth.

**Explain-back (full track).** The researcher says in a sentence or two what the
change does and why. The agent then compares that with what the code actually
does. A mismatch is a *found gap*: either the explanation or the change needs
work ([L299-L300](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/process.md#L299-L300)).

**Understanding debt (fast track).** When the researcher chooses to move quickly,
the agent labels the PR `understanding-debt`, creates a follow-up issue, and
marks related wiki pages `needs-review`
([L301-L303](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/process.md#L301-L303)). The debt is visible and gets
scheduled rather than forgotten. The trivial list starts conservative and the
researcher may recalibrate it ([L302-L303](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/process.md#L302-L303)).

**Example.** The agent proposed the full track for
[PR #11](https://github.com/Motor-Learning-Lab/HILD/pull/11). The recorded
approval, "PR #11 approved", named no track, and the agent's comment says so
([comment](https://github.com/Motor-Learning-Lab/HILD/pull/11#issuecomment-6740215462)).
That is consistent with the process: a particular comment phrase is not required
([L287-L289](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/process.md#L287-L289)).

## Why the agent never merges

Four decisions are kept separate: review depth, explicit permission to execute,
PR acceptance and merging
([L303-L304](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/process.md#L303-L304)). The researcher alone approves the
final merge and performs it ([L288-L290](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/process.md#L288-L290)).
[Decision 0008](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/decisions/0008-independent-work-and-human-acceptance.md)
records why: the original tracks distinguished trivial changes by whether a review
comment was required, and in practice that distinction "did not function as intended"
([Context, L18-L23](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/decisions/0008-independent-work-and-human-acceptance.md#L18-L23)). Review *depth* is therefore separate from the *acceptance* decision, which the human alone makes
([item 4, L43-L47](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/decisions/0008-independent-work-and-human-acceptance.md#L43-L47)).
Even autonomous work may not be merged or presented as accepted
([L169-L173](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/process.md#L169-L173)). After the merge, the agent updates
plan, journal and agreed wiki pages ([L126-L128](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/process.md#L126-L128);
see [[Concept-durable-state]]).

## Easy to get wrong

- Treating the draft PR, or a link posted as a status update, as a request for
  review.
- Assuming a PR comment is required to approve, or that a comment alone merges.
  Neither is true of this process version
  ([L287-L290](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/process.md#L287-L290)).
- Patching the explanation with an "edit:" line after review instead of rewriting
  it, so the reader must combine two versions.
- Choosing the fast track and not creating the debt record.
- Assuming a long explanation suits a big change. The process says the opposite:
  split the change.

## Questions for the reviewer

- The process lists `understood` as a wiki status the reviewer sets
  ([L341](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/process.md#L341-L341)), but the fast track marks pages
  `needs-review`. Is a page that the reviewer previously marked `understood`
  expected to change to `needs-review` when a fast-track PR affects it?
  The source does not say.
- "Trivial" includes `explore_` notebooks
  ([L294](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/process.md#L294-L294)), which is a convention of the original
  research project. Should this entry be treated as local to that project?

## Related pages

[[Concept-hild-in-brief]] · [[Concept-scope-agreements]] · [[Concept-understanding-map]] · [[Concept-durable-state]] · [[Process-skills-session-cycle]] · [[Guide-hild-in-an-hour]]
