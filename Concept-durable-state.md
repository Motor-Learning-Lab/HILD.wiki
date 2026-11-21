| | |
|---|---|
| **Kind** | concept |
| **Status** | needs-review |
| **Describes** | [`HILD/process.md`](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/process.md) on `integration/scope-12` at [`0688ae8`](https://github.com/Motor-Learning-Lab/HILD/tree/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36) (not yet on `main`) |

## Why this page exists

An agent's chat session can end without warning and does not carry over to the next one. If the project's goals, decisions and progress lived only in chat, you would have to re-explain the project each time, and anything unrecorded would be lost. HILD's fourth required outcome is "recoverable development state": goals, progress, decisions, tests and unresolved questions that stay accessible beyond any one chat session ([L25-L26](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/process.md#L25-L26)).

After reading this page you should be able to explain:

1. what the plan, the journal and the decision records each hold, and why they are kept apart;
2. when they are updated, and why that is at milestones and not "at the end";
3. how each one is changed: plan rewritten, journal appended, decisions only through a reviewed pull request.

This page summarizes the process; it is not the rule. Each claim links to its source lines.

## Requirement versus reference implementation

The process states the requirement first: goals, decisions, significant results, open questions, progress and any deferred human decisions must survive a chat, stay connected to the evidence behind them, and keep the *current plan* distinct from the *factual history* ([L464-L467](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/process.md#L464-L467)). The reference implementation is plain Markdown files in the repository: "State lives in files, not in chat" ([L469](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/process.md#L469); plan and journal Markdown files are among the reference mechanisms named in [decision 0007](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/decisions/0007-process-vs-reference-implementation.md#L19)). The paths below are defaults; a host project may map each one elsewhere ([L62-L66](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/process.md#L62-L66), [L75-L77](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/process.md#L75-L77)).

## The three kinds of record

| | Plan | Journal | Decision records |
|---|---|---|---|
| Default file | `HILD/plan.md` | `HILD/journal/YYYY-MM-DD.md` | `HILD/decisions/NNNN-short-title.md` |
| Answers | Where are we and what is next? | What happened? | Why did we choose this? |
| Changed by | Rewriting in place | Adding to it | A new record, via a reviewed PR |
| Source | [L483-L490](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/process.md#L483-L490) | [L492-L503](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/process.md#L492-L503) | [L506-L536](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/process.md#L506-L536) |

The "where each thing lives" table gives the same three homes ([L389-L391](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/process.md#L389-L391)).

### Plan

- **Holds:** current goals, current state and the ordered next steps, "nothing else" ([L485](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/process.md#L485)).
- **Changed by:** rewriting it in place; old versions remain in `main`'s history ([L488-L489](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/process.md#L488-L489)).
- **Read:** at the start of every session ([L490](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/process.md#L490)).
- **Example:** "Step 1 done; step 2 is writing the concept pages; next is updating the home page." Once step 2 finishes, that sentence is replaced, not appended to.

### Journal

- **Holds:** a factual log of the work: decisions, links to evidence, provisional actions and deferred permission points where relevant ([L494-L495](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/process.md#L494-L495)).
- **Layout:** one file per day; a second session the same day adds a `## Session N` section ([L496-L497](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/process.md#L496-L497)). The [template](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/templates/journal-entry.md#L1-L12) asks for a goal, what was done (with links) and open questions; optional sections cover results, findings, decisions and permission points ([L14-L30](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/templates/journal-entry.md#L14-L30)).
- **Changed by:** adding to the current session's section at each milestone, so the entry is always complete up to the last milestone ([L498-L499](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/process.md#L498-L499)).
- **Read:** the latest entry at startup, earlier entries when resuming a thread ([L501-L502](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/process.md#L501-L502)).
- **Entries are history.** Past entries are not rewritten except to fix errors, and the correction says so ([L503](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/process.md#L503)).
- **Example:** "X fails on Windows; dead end, see issue" stays in the journal even after the plan has moved on.

### Decision records

- **Holds:** consequential choices that constrain future work, with their reasoning and rejected alternatives ([L508-L510](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/process.md#L508-L510), [L533-L534](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/process.md#L533-L534)). Minor choices go in the journal instead ([L535](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/process.md#L535)).
- **Format:** the [decision-record template](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/templates/decision-record.md#L1-L26): relationship to earlier decisions, context, decision, why, consequences, validation.
- **Accepted by a pull request.** The agent drafts the record; you accept it by reviewing and merging a PR on the *read* track. The agent never commits a decision directly to `main` ([L516-L520](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/process.md#L516-L520)). The lifecycle repeats this exception ([L130-L133](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/process.md#L130-L133)).
- **Never rewritten to change history.** A new decision may modify, overrule specific provisions of, or replace an earlier one. It must link the predecessor, state the precise effect and what still applies, and explain its reasoning; the earlier record remains historical evidence ([L508-L515](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/process.md#L508-L515)).
- **Superseded, not deleted.** The PR that introduces a successor also edits the *beginning* of each affected older record with a prominent link and a summary of the intended effect, distinguishing "proposed" from "accepted" supersession; the older content stays intact ([L521-L527](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/process.md#L521-L527)). Decision records are the stated exception to deleting superseded files ([L598](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/process.md#L598)).
- **The current rule lives elsewhere.** When a successor is accepted, the operative rule is updated in `process.md` or the project rules, so nobody has to untangle conflicting historical decisions to know the current rule ([L528-L532](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/process.md#L528-L532)).
- **Example:** decision 0006 opens with a "proposed partial supersession (not yet accepted)" notice pointing to decision 0008 ([L3-L10](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/decisions/0006-scope-issue-approval-gate.md#L3-L10)). Decision 0007 says a proposed [decision 0008](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/decisions/0008-independent-work-and-human-acceptance.md#L1-L3) would qualify [decision 0006](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/decisions/0006-scope-issue-approval-gate.md#L3-L10) ([L44-L47](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/decisions/0007-process-vs-reference-implementation.md#L44-L47)). The researcher [approved 0007, 0008 and the partial supersession of 0006 on PR #13](https://github.com/Motor-Learning-Lab/HILD/pull/13#issuecomment-6422857797); by agreement, the files change to `Accepted` when the integration branch reaches `main`. Until then, these files show what a pending supersession looks like.

## When they are updated: milestones

The agent cannot know when a session will end, so the plan and journal are updated at milestones, not at the end ([L471-L472](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/process.md#L471-L472)):

- a sub-step of agreed work is finished and pushed;
- a PR is opened, marked ready or merged;
- a significant result, finding or dead end;
- a decision is made, or a deferred authorization creates provisional work;
- context is compacted (hooks ask the summary to keep unrecorded milestones and remind the agent to record them);
- at session start, if the last session's work is missing from the journal, the agent fills it in from git history first ([L474-L481](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/process.md#L474-L481)).

The lifecycle repeats this: update plan and journal at meaningful milestones while the PR is open, push each milestone, then finalize after merge ([L107-L111](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/process.md#L107-L111), [L126-L128](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/process.md#L126-L128)). Independent work adds *permission points* to the journal ([L562-L564](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/process.md#L562-L564)).

## Easy to get wrong

- **Plan versus journal.** A history of events in the plan, or a "current state" in the journal, defeats the separation the process asks for ([L464-L467](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/process.md#L464-L467)).
- **Chat is not a record.** Something said in conversation but not written to one of these files is, by this process, not durable.
- **Committing a decision straight to `main`.** The process forbids it ([L519-L520](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/process.md#L519-L520)).
- **Described is not installed.** The compaction hooks and session-start gap check are described, but "a procedure described here is not evidence it has been installed or tested" ([L72-L74](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/process.md#L72-L74)).

## Not yet specified

**Where plan updates are committed between milestones.** The plan is "rewritten in place", with old versions "in `main`'s history" ([L488-L489](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/process.md#L488-L489)). During work, the plan and journal are also updated on pull-request branches ([L107-L109](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/process.md#L107-L109)). Which branch a plan update made during open work belongs on is **not yet specified**, and the process now says so ([L505-L506](https://github.com/Motor-Learning-Lab/HILD/blob/81d43ad/HILD/process.md#L505-L506), added by [PR #25](https://github.com/Motor-Learning-Lab/HILD/pull/25)).

## Related pages

[[Concept-hild-in-brief]], [[Concept-understanding-map]], [[Concept-session-orientation]], [[Concept-review-and-acceptance]], [[Process-skills-session-cycle]], [[Guide-hild-in-an-hour]]
