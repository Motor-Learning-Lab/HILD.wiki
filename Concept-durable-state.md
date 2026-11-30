| | |
|---|---|
| **Kind** | concept |
| **Status** | needs-review |
| **Describes** | [`HILD/process.md`](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/process.md) §5, the [plan-and-journal topic](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/process/plan-and-journal.md) and the [decision-records topic](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/process/decision-records.md) on `main` at [`52e30f6`](https://github.com/Motor-Learning-Lab/HILD/tree/52e30f6590285e110babafddaf242f0e1624c9fe) |

## Why this page exists

An agent's chat session can end without warning and does not carry over to the next one. If the project's goals, decisions and progress lived only in chat, you would have to re-explain the project each time, and anything unrecorded would be lost. HILD's fourth required outcome is "recoverable development state": "the goals, progress, decisions, tests and unresolved questions remain accessible beyond any one chat session" ([L21-L22](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/process.md#L21-L22)).

After reading this page you should be able to explain:

1. what the plan, the journal and the decision records each hold, and why they are kept apart;
2. when they are updated, and why that is at milestones and not "at the end";
3. how each one is changed: plan rewritten, journal added to, decisions only through a reviewed pull request.

This page summarizes the process; it is not the rule. Each claim links to its source lines.

**Where the rules are.** What each record is, and when it is updated, is in the process, [§5](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/process.md#L169-L208), which every session reads. How to write each one is in two topic files the agent reads before writing them: [plan and journal](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/process/plan-and-journal.md) and [decision records](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/process/decision-records.md).

## Requirement versus reference implementation

The process states the requirement first: "State lives in files, not in chat. Goals, decisions, significant results, open questions, progress and any deferred human decisions must survive a chat and stay connected to the evidence that produced them" ([L171-L173](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/process.md#L171-L173)). The reference implementation is plain Markdown files in the repository (named among the reference mechanisms in [decision 0007, L19](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/decisions/0007-process-vs-reference-implementation.md#L19)). The paths below are defaults; a host project may record other locations ([L39-L41](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/process.md#L39-L41)).

## The three kinds of record

| | Plan | Journal | Decision records |
|---|---|---|---|
| Default file | `HILD/plan.md` | `HILD/journal/YYYY-MM-DD.md` | `HILD/decisions/NNNN-short-title.md` |
| Answers | Where are we and what is next? | What happened? | Why did we choose this? |
| Changed by | Rewriting in place | Adding to it | A new record, via a reviewed PR |
| What it is | [§5 L187-L188](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/process.md#L187-L188) | [L189-L191](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/process.md#L189-L191) | [L192-L198](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/process.md#L192-L198) |
| How to write it | [topic L8-L14](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/process/plan-and-journal.md#L8-L14) | [topic L16-L25](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/process/plan-and-journal.md#L16-L25) | [topic](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/process/decision-records.md) |

The process's map of homes gives the same three ([§8, L259-L261](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/process.md#L259-L261)).

### Plan

- **Holds:** "the current goals, the current state and the ordered next steps. Nothing else" ([L187-L188](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/process.md#L187-L188)).
- **Changed by:** rewriting it in place; old versions remain in `main`'s history ([topic L12](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/process/plan-and-journal.md#L12)).
- **Read:** at the start of every session ([process L203-L204](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/process.md#L203-L204)).
- **Example:** "Step 1 done; step 2 is writing the concept pages; next is updating the home page." Once step 2 finishes, that sentence is replaced, not added to.

### Journal

- **Holds:** "the factual history of the work: decisions, links to evidence, provisional actions and deferred permission points" ([L189-L191](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/process.md#L189-L191)).
- **Layout:** one file per day; a second session the same day adds a `## Session N` section ([topic L18-L19](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/process/plan-and-journal.md#L18-L19)). The [template](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/templates/journal-entry.md#L1-L12) asks for a goal, what was done (with links) and open questions; optional sections cover results, findings, decisions and permission points ([L14-L30](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/templates/journal-entry.md#L14-L30)).
- **Changed by:** adding to the current session's section at each milestone, so the entry is always complete up to the last milestone ([topic L20-L21](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/process/plan-and-journal.md#L20-L21)).
- **Read:** the latest entry at startup ([process L203-L204](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/process.md#L203-L204)); earlier entries when resuming a thread of work ([topic L23-L24](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/process/plan-and-journal.md#L23-L24)).
- **Entries are history.** Past entries are not rewritten ([process L190-L191](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/process.md#L190-L191)), except to fix errors, and the correction says so ([topic L25](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/process/plan-and-journal.md#L25)).
- **Example:** "X fails on Windows; dead end, see issue" stays in the journal even after the plan has moved on.

### Decision records

- **Holds:** consequential choices and their reasoning, "so future work can recover what is currently decided and why" ([L192-L193](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/process.md#L192-L193)): tools, models, conventions and rejected alternatives worth remembering. Minor choices go in the journal ([topic L35-L37](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/process/decision-records.md#L35-L37)).
- **Format:** the [decision-record template](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/templates/decision-record.md): relationship to earlier decisions, context, decision, why, consequences, validation.
- **Accepted by a pull request.** Decision records "arrive only through a reviewed PR, never by a direct commit to `main`" ([L193-L194](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/process.md#L193-L194)). The agent drafts the record; you accept it by reviewing and merging a PR on the *read* track ([topic L19-L23](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/process/decision-records.md#L19-L23)). The lifecycle repeats this exception ([L81-L83](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/process.md#L81-L83)).
- **Never rewritten to change history.** "A decision is never rewritten to present a changed judgment as the original one: a later decision modifies, overrules or replaces it, and the earlier one remains historical evidence" ([L194-L197](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/process.md#L194-L197)). The new record links its predecessor, states the precise effect and what still applies ([topic L11-L15](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/process/decision-records.md#L11-L15)).
- **A notice at the top, not the bottom.** The PR that introduces a successor also edits the *beginning* of each affected older record with a prominent link and a summary of the effect, distinguishing proposed from accepted supersession ([topic L24-L30](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/process/decision-records.md#L24-L30)). Decision records are the one exception to deleting superseded files ([git topic L37](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/process/git.md#L37)).
- **The current rule lives in the process.** "The current rule is always stated in this process, so no one has to reconcile old decisions to know it" ([L197-L198](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/process.md#L197-L198); [topic L31-L34](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/process/decision-records.md#L31-L34)).
- **Read the titles first.** "Before deciding or changing anything in an area, read the titles of its decision records and the successor notices at their tops" ([L200-L201](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/process.md#L200-L201)).
- **Example:** [decision 0012](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/decisions/0012-process-spine-and-topic-files.md) opens with a notice that [decision 0013](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/decisions/0013-narrow-spine-by-unprompted-need.md) modified it, saying which of its provisions were replaced and which still apply ([0012 L3](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/decisions/0012-process-spine-and-topic-files.md#L3)). 0013 in turn lists exactly what of 0012 is still in force ([0013 L5-L11](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/decisions/0013-narrow-spine-by-unprompted-need.md#L5-L11)). Neither file was rewritten to pretend the other did not exist.

## When they are updated: milestones

"The agent cannot tell when a session will end, so the plan and journal are updated at **milestones**, not at the end" ([L173-L175](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/process.md#L173-L175)):

- a sub-step of agreed work is finished and pushed;
- a PR is opened, marked ready, or merged;
- a significant result, finding or dead end;
- a decision is made, or a deferred authorization creates provisional work;
- context is compacted: record any unrecorded milestones straight afterwards (hooks ask the summary to keep them, [topic L29-L30](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/process/plan-and-journal.md#L29-L30));
- at session start, if the last session's work is missing from the journal, the agent fills it in from Git history before anything else ([L177-L183](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/process.md#L177-L183)).

Independent work adds *permission points* to the journal ([L122-L124](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/process.md#L122-L124)).

## Easy to get wrong

- **Plan versus journal.** A history of events in the plan, or a "current state" in the journal, defeats the separation.
- **Chat is not a record.** Something said in conversation but not written to one of these files is, by this process, not durable.
- **Committing a decision straight to `main`.** The process forbids it ([L193-L194](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/process.md#L193-L194)).
- **Described is not installed.** The compaction hooks are described, but "a procedure described here is not evidence that it has been installed or tested" ([L33-L35](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/process.md#L33-L35)).

## Where updates are committed, and when they are decisions

This section describes `main` at [`3bb0942`](https://github.com/Motor-Learning-Lab/HILD/commit/3bb0942768fab739f1ce912be4ca5dc4ccaa3de1), after [PR #52](https://github.com/Motor-Learning-Lab/HILD/pull/52) ([scope #42](https://github.com/Motor-Learning-Lab/HILD/issues/42)). The process separates two kinds of update ([process §5, L201-L207](https://github.com/Motor-Learning-Lab/HILD/blob/3bb0942768fab739f1ce912be4ca5dc4ccaa3de1/HILD/process.md#L201-L207)):

- **Recording what happened is memory, not a decision.** Journal entries, and plan updates that only record finished work, are committed straight to `main` at each milestone, even while a PR is open. The agent needs no approval, and reports them to you.
- **Changing what you intend to do is a decision,** handled in proportion to its size. The prospective plan is the goals, the order or content of the next steps, and what is deferred ([topic, L13-L15](https://github.com/Motor-Learning-Lab/HILD/blob/3bb0942768fab739f1ce912be4ca5dc4ccaa3de1/HILD/process/plan-and-journal.md#L13-L15)).

How a change to the prospective plan is handled is a judgment, not a fixed procedure ([topic, L33-L42](https://github.com/Motor-Learning-Lab/HILD/blob/3bb0942768fab739f1ce912be4ca5dc4ccaa3de1/HILD/process/plan-and-journal.md#L33-L42)):

| Change | How it is handled |
|---|---|
| Small | Made on `main` and reported. It needs no scope or PR of its own |
| Arises while working on a PR | Can be part of that PR without amending the scope, perhaps with a comment on the scope issue |
| New intended work | Needs a scope |
| Mixed with recording | Follows whichever rule its prospective part falls under |

- **Example:** "PR #12 is merged" is recording. "Do the calibration before the model fit" changes the prospective plan.
- **A plan change does not need a decision record by itself.** One is written when future work should be able to recover the choice and its reasons. It still reaches `main` only through a reviewed PR.
- **Small fixes to other files** still go straight to `main` only when you explicitly allow it ([process §2, L81-L84](https://github.com/Motor-Learning-Lab/HILD/blob/3bb0942768fab739f1ce912be4ca5dc4ccaa3de1/HILD/process.md#L81-L84)).

[Decision 0014](https://github.com/Motor-Learning-Lab/HILD/blob/3bb0942768fab739f1ce912be4ca5dc4ccaa3de1/HILD/decisions/0014-recording-needs-no-approval.md) gives the reasons.

## Related pages

[[Concept-hild-in-brief]] · [[Concept-understanding-map]] · [[Concept-session-orientation]] · [[Concept-review-and-acceptance]] · [[Process-skills-session-cycle]] · [[Guide-hild-in-an-hour]]
