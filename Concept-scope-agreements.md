| | |
|---|---|
| **Kind** | concept |
| **Status** | draft |
| **Describes** | [`HILD/process.md`](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/process.md) on `integration/scope-12` at [`0688ae8`](https://github.com/Motor-Learning-Lab/HILD/tree/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36) (not yet on `main`) |

## The idea

Before an agent does a piece of non-trivial work, HILD wants a short, written
**agreement** between the researcher and the agent about that work. This
agreement is called a **scope**. It is the boundary on the agent's authority:
what it may do, what it may not, and how everyone will know it is finished.

The process says the aim is that the agent's authority and the expected result
become *inspectable* ([L137-L143](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/process.md#L137-L143)). This is the
first of the five outcomes HILD requires, "agreed authority"
([L14-L18](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/process.md#L14-L18)). See [[Concept-hild-in-brief]] for the
other four.

**Requirement versus reference implementation.** What HILD requires is an
inspectable account of goal, boundaries, evidence and autonomy that the
researcher approves. Writing it as a GitHub issue labelled `scope` is the
*reference implementation* of that requirement
([L31-L37](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/process.md#L31-L37),
[L99-L103](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/process.md#L99-L103)). If GitHub is unavailable, another
durable tracker can serve, provided the researcher can inspect and approve the
actual record and later sessions can find the approval. The process states that
a casual conversation with no reviewable record is **not** an equivalent
([L49-L58](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/process.md#L49-L58)). The rest of this page describes the
GitHub version.

## What a scope contains: four questions

A finished scope answers four questions
([L180-L184](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/process.md#L180-L184)):

| Question | Section of the issue template |
|---|---|
| **Goal**: what, and why | `Goal` ([L3-L6](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/templates/scope-issue.md#L3-L6)) |
| **Boundaries**: what is in and out | `In scope`, `Out of scope` ([L8-L17](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/templates/scope-issue.md#L8-L17)) |
| **Evidence**: how success is recognized | `Done when` ([L29-L33](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/templates/scope-issue.md#L29-L33)) |
| **Autonomy**: what the agent may do without asking again | `Stopping points and autonomy` ([L19-L27](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/templates/scope-issue.md#L19-L27)) |

A **stopping point** is a standing checkpoint at which the agent must ask first,
for example before adding a dependency. A scope can lift specific ones.

**Example.** [Scope #20](https://github.com/Motor-Learning-Lab/HILD/issues/20)
("Build HILD's understanding map for its code and skills") is a scope issue
labelled `scope`. This page is being written under it.

## Two agreements, not one

The process says ordinary GitHub scoping involves **two distinct agreements**
([L150-L157](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/process.md#L150-L157)):

1. The researcher agrees to **record a proposed scope issue**. The agent creates
   the issue, shares its link, briefly says what it authorizes and excludes,
   and **stops**.
2. The researcher reads the **actual issue** and approves it or asks for changes.

A chat "OK", even to a good summary, is not approval of an issue the researcher
has not seen ([L154-L157](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/process.md#L154-L157)). If the issue cannot be
created, the agent shows a draft and resolves the blocker; it does not start
implementing on the strength of the draft.

**Why.** [Decision 0006](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/decisions/0006-scope-issue-approval-gate.md)
records what went wrong in the first onboarding test: the agent agreed a scope
in conversation, created the issue, then moved toward installation without the
researcher approving the issue itself
([Context, L17](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/decisions/0006-scope-issue-approval-gate.md#L17-L17)).
The durable issue is the boundary on the agent's authority, so the researcher
needs something to read and correct before changes begin
([L29](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/decisions/0006-scope-issue-approval-gate.md#L29-L29)). The
decision also says no automated GitHub enforcement is claimed
([L31](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/decisions/0006-scope-issue-approval-gate.md#L31-L31)); the gate
is a convention the agent follows.

## Recording approval

Approval must be recorded **in the issue, before work starts**. Either the
researcher comments there, or the agent records approval given in chat,
attributed to the researcher rather than written as the agent's own approval,
and the record identifies the agreed issue
([L159-L163](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/process.md#L159-L163)).

**Examples.** [Scope #20](https://github.com/Motor-Learning-Lab/HILD/issues/20)
carries a comment beginning "Researcher approval recorded". It quotes the
researcher's words from a Claude Code session and says which issue it refers to.
[Scope #18](https://github.com/Motor-Learning-Lab/HILD/issues/18) has the same
kind of comment, worded as approval "of this issue as written at that time". That
phrase matters for *Changing a scope*, below.

**A related example.** Approvals given later within a scope are recorded the same way. Step 1 of scope #20 posted a page plan with four choices. The
researcher replied "Scope #20 seems fine. Let's do it." The agent recorded that
in a separate comment, said how it *interpreted* the reply (as accepting the
plan's recommended answers), and noted the researcher may correct it
([comment](https://github.com/Motor-Learning-Lab/HILD/issues/20#issuecomment-7068262692)).

Creating an issue, approving an installer preview and approving a PR are
**different decisions**; none stands in for scope approval
([L164-L165](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/process.md#L164-L165)).

## Changing a scope

A material amendment needs renewed review and approval of the revised scope
([L162-L163](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/process.md#L162-L163)). A proposed change is linked to the
original issue, and the earlier approval does not automatically extend to it
([L173-L175](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/process.md#L173-L175)). An agent merely recording a change
does not make it approved ([L142-L143](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/process.md#L142-L143)).

## Building a scope through dialogue

The four questions describe a *finished* agreement, **not four questions to ask
in order**. The agent develops them in natural conversation, uses what the
researcher has already said, offers relevant expertise and reflects back the
emerging agreement ([L183-L187](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/process.md#L183-L187)). When a sensible,
reversible default exists, the agent recommends it, says why, and mentions that
alternatives exist. It presents a small set of alternatives only when a real
tradeoff needs a choice, never every option as a questionnaire
([L189-L193](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/process.md#L189-L193)). The finished issue may be detailed
even if the conversation was short ([L195-L196](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/process.md#L195-L196)).

A "yes" to *working on a scope* is not approval of the finished scope and not
permission to implement ([L185-L187](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/process.md#L185-L187)).

**Why.** [Decision 0005](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/decisions/0005-conversational-scope-building.md)
comes from the same first test: the agent overwhelmed a new researcher with
technical inventory, a complete proposed scope and an installation question,
before explaining how HILD could help
([Context, L5](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/decisions/0005-conversational-scope-building.md#L5-L5)).
For newcomers, the process names an
[onboarding companion](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/process.md#L198-L202) as the single procedural
home for the guided first-scope conversation. See [[Process-skill-hild-scope]].

## What the agent may do inside an approved scope

Work inside an approved scope is **authorized for execution, not accepted as a
result**. In ordinary supervised work the agent stops and asks before exceeding
it ([L167-L169](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/process.md#L167-L169)).

Without extra permission the agent may read, search, edit locally, run tests,
use normal Git, and create or comment on issues and PRs within the scope. It
must still ask before new classes or helper functions, new directories or
auxiliary-file kinds, dependency changes, destructive or hard-to-reverse
changes, and external side effects, *unless the approved scope delegates them*
([L554-L561](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/process.md#L554-L561)).

### Independent work: a separate, explicit mandate

If the researcher **explicitly authorizes independent work**, the agent may pass
ordinary stopping points. It must record each deferred permission and the
provisional work built on it, present the changed scope for later approval, and
not merge or represent that work as accepted
([L169-L173](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/process.md#L169-L173)). Permission to continue is not
approval of the choices made along the way
([L541-L550](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/process.md#L541-L550)).

[Decision 0008](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/decisions/0008-independent-work-and-human-acceptance.md)
adds that the agent must not infer such a mandate from ambiguous agreement to
discuss scope ([item 3, L39-L42](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/decisions/0008-independent-work-and-human-acceptance.md#L39-L42)),
and that an irreversible action on an external system is not made safe by
calling it provisional
([item 5, L48-L50](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/decisions/0008-independent-work-and-human-acceptance.md#L48-L50)).
In the reference implementation the deferred points go in the journal's
`Permission points` ([L562-L565](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/process.md#L562-L565); see
[[Concept-durable-state]]).

## Easy to get wrong

- Treating a chat "yes" to a summary, or to starting scoping, as approval.
- Writing the approval record as the agent's own approval instead of attributing
  it to the researcher.
- Letting a scope drift. The right move is to propose a change to the issue; the
  old approval does not cover it ([L173-L175](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/process.md#L173-L175)).
- Reading "approved scope" as "accepted result". Approving the scope and
  accepting the finished work are separate; see [[Concept-approval-tracks]].
- Treating independent work as approval of its interim choices.

## Questions for the reviewer

- Decision 0006's status is `Accepted` ([L13](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/decisions/0006-scope-issue-approval-gate.md#L13)), but one of its section headings still reads "Decision proposed" ([L19](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/decisions/0006-scope-issue-approval-gate.md#L19)). Should the heading be corrected when the decision statuses are updated?

Decisions 0007 and 0008 still say `Proposed`, and 0006 opens with a notice that 0008's partial supersession is "not yet accepted" ([L3-L10](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/decisions/0006-scope-issue-approval-gate.md#L3-L10)). This is expected: the researcher [approved all three on PR #13](https://github.com/Motor-Learning-Lab/HILD/pull/13#issuecomment-6422857797), and the files are updated when the integration branch reaches `main`.

## Related pages

[[Concept-hild-in-brief]] · [[Concept-approval-tracks]] · [[Concept-durable-state]] · [[Process-skill-hild-scope]] · [[Guide-hild-in-an-hour]]
