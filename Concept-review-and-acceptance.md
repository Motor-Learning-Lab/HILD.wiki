| | |
|---|---|
| **Kind** | concept |
| **Status** | needs-review |
| **Describes** | [`HILD/process.md`](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/process.md) §3, §4 and §6, and the [review topic](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/process/review.md) on `main` at [`52e30f6`](https://github.com/Motor-Learning-Lab/HILD/tree/52e30f6590285e110babafddaf242f0e1624c9fe) |

## The idea

When an agent finishes a change, HILD asks two separate things of the researcher: *understand it* to a depth that suits the change, and then *decide whether to accept it*. This page covers both halves: the **explanation** the agent writes so you can understand the change, and the four **review tracks** that set how deep the review goes.

The process puts the principle first: "Producing work is not accepting it. The researcher decides whether to accept every change, including a trivial one. Review depth is proportional to the change and never substitutes for acceptance. **The agent never accepts or merges on the researcher's behalf.**" ([§3, L87-L90](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/process.md#L87-L90)). This is the third of HILD's five outcomes, "meaningful review" ([L19-L20](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/process.md#L19-L20); see [[Concept-hild-in-brief]]).

**Requirement versus reference implementation.** HILD requires inspectable change and human acceptance. The pull request (PR), its description, a draft PR and a squash merge are the *reference implementation* ([L27-L30](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/process.md#L27-L30)). A **draft PR** is a GitHub pull request marked as not ready to merge; a **squash merge** collapses the branch into a single commit on `main`.

**Where the rules are.** The principles for anything written to you, explanations included, are in the process, [§4](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/process.md#L138-L167). The explanation format and the review tracks are in the [review topic file](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/process/review.md), which the agent reads before writing an explanation or asking for review ([L3-L8](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/process/review.md#L3-L8)).

## Part 1: the explanation

The PR "explains the change as it now stands, with its evidence, so the researcher can judge it" ([process L68-L69](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/process.md#L68-L69)). Every explanation is "a real check of the researcher's understanding, not a request for an OK" ([L140-L141](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/process.md#L140-L141)).

From the process ([§4](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/process.md#L138-L167)), for all writing to you:

- **Write for someone who does not know HILD's terms.** Name who acts and what they do, explain terms when first used, give concrete examples, and separate working capabilities from proposals and untested behavior ([L143-L148](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/process.md#L143-L148)).
- **One sitting, one method.** If a change cannot be explained in about fifteen minutes, it is too big and gets split; you may adjust the limit. A method you have not seen before comes with background (a concept page in the wiki) and a check against a result you already trust ([L155-L161](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/process.md#L155-L161)).
- **"I don't get it" is always a good answer.** It means the explanation or code needs work, never that you failed ([L162-L163](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/process.md#L162-L163)).
- **Every reference is a real link,** and every claim about code links to the exact lines ([L164-L167](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/process.md#L164-L167)).

From the [review topic](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/process/review.md), for explanations in particular:

- **Purpose first**, then **two or three things you should understand** afterwards ([L12-L15](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/process/review.md#L12-L15)). If the change cannot be tied to a goal, the explanation should say so: a warning sign.
- **Layers.** A plain-language summary first, then the important parts, evidence and consequences. Sections with nothing to say are omitted ([L16-L21](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/process/review.md#L16-L21)). The default layout is the [PR explanation template](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/templates/pr-explanation.md): Purpose, What you should understand, Summary, Walkthrough, Evidence, Consequences, Wiki pages, Review track.
- **Permalinks.** A link to code is a GitHub permalink, tied to one commit so it never moves. Bare `#12` references link only in issue and PR text, never in a repository file or the wiki ([L22-L28](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/process/review.md#L22-L28)).
- **Load-bearing versus boilerplate.** The walkthrough labels code as "read this" or "skim" ([L29-L30](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/process/review.md#L29-L30)).
- **Rewrite in place.** After review the explanation is rewritten to match the current change, not patched. What changed in response to review is recorded at the very end, in a dated *Changes after review* section ([L38-L42](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/process/review.md#L38-L42)).
- **Wiki pages are part of the explanation.** A *Wiki pages* section lists *relevant pages* (existing ones the change relies on, with their status) and *proposed pages*. A concept page you need in order to follow the change is written before review; code pages after the merge ([L43-L51](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/process/review.md#L43-L51); see [[Concept-understanding-map]]).

If independent work left provisional choices, the explanation surfaces them ([process L122-L124](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/process.md#L122-L124)); the template has an optional *Deferred human decisions* section for this (see [[Concept-scope-agreements]]).

## Part 2: how deep to review — the four tracks

The agent gives the actual PR link and the current explanation and asks for review. The PR description proposes a track; you choose, and may choose another. "A draft PR or merely sending a status link does not constitute human review" ([review topic L55-L61](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/process/review.md#L55-L61)).

| Track | For | Review expected |
|---|---|---|
| **Trivial** | Typos, plain wording changes, pinned dependency bumps | Brief inspection; no formal explain-back |
| **Read** | Documentation, process text, decision records | Read the change and raise questions |
| **Full** | Code and changes whose behavior is not evident from text | Explain back what changed and why; the agent checks that against actual behavior |
| **Fast** | Code, when immediate detailed review is not worthwhile | Confirm purpose, inputs and outputs, and affected areas |

(Source: [L63-L68](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/process/review.md#L63-L68).) On **every** track you accept and merge; the tracks differ only in review depth.

**Explain-back (full track).** You say in a sentence or two what the change does and why. The agent compares that with what the code actually does. A mismatch is a *found gap*: either the explanation or the change needs work ([L70-L71](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/process/review.md#L70-L71)).

**Understanding debt (fast track).** When you choose to move quickly, the agent labels the PR `understanding-debt`, creates a follow-up issue, and marks related wiki pages `needs-review` ([L72-L73](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/process/review.md#L72-L73)). The debt is visible and gets scheduled rather than forgotten. The trivial list starts conservative and you may recalibrate it ([L73-L74](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/process/review.md#L73-L74)).

**On every track, accepting a PR is not understanding a page.** "Accepting a PR does not by itself mean that any related page is understood" ([process §6, L215-L216](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/process.md#L215-L216)). Any page whose subject a merged change alters becomes `needs-review`, even one you had marked `understood` ([understanding-map topic L49-L51](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/process/understanding-map.md#L49-L51)).

**Example.** The agent proposed the full track for [PR #11](https://github.com/Motor-Learning-Lab/HILD/pull/11). The recorded approval, "PR #11 approved", named no track, and the agent's comment says so ([comment](https://github.com/Motor-Learning-Lab/HILD/pull/11#issuecomment-6740215462)). That is consistent with the process: "a specific comment phrase is **not** mandatory for PR acceptance" ([review topic L58-L59](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/process/review.md#L58-L59)).

## Why the agent never merges

"Review depth, permission to proceed, acceptance of a PR and merging are separate decisions" ([process L90-L91](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/process.md#L90-L91)). You alone approve the final merge and perform it ([review topic L60](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/process/review.md#L60)); branches reach `main` only through a reviewed PR, as a squash merge ([process §7, L235-L236](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/process.md#L235-L236)).

[Decision 0008](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/decisions/0008-independent-work-and-human-acceptance.md) records why: the original tracks distinguished trivial changes by whether a review comment was required, and in practice that distinction "did not function as intended" ([L18-L23](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/decisions/0008-independent-work-and-human-acceptance.md#L18-L23)). Review *depth* is therefore separate from the *acceptance* decision, which the human alone makes ([item 4, L43-L47](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/decisions/0008-independent-work-and-human-acceptance.md#L43-L47)). Even under an independent-work mandate the agent keeps the PR draft and does not merge or publish as accepted ([process L126-L127](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/process.md#L126-L127)). After the merge, the plan, journal and agreed wiki pages record the result ([L74-L76](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/process.md#L74-L76); see [[Concept-durable-state]]).

## Easy to get wrong

- Treating the draft PR, or a link posted as a status update, as a request for review.
- Assuming a PR comment is required to approve, or that a comment alone merges. Neither is true ([review topic L58-L61](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/process/review.md#L58-L61)).
- Patching the explanation with an "edit:" line after review instead of rewriting it, so the reader must combine two versions.
- Choosing the fast track and not creating the debt record.
- Assuming a long explanation suits a big change. The process says the opposite: split the change.

## Related pages

[[Concept-hild-in-brief]] · [[Concept-scope-agreements]] · [[Concept-understanding-map]] · [[Concept-durable-state]] · [[Process-skills-session-cycle]] · [[Guide-hild-in-an-hour]]
