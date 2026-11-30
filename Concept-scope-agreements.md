| | |
|---|---|
| **Kind** | concept |
| **Status** | needs-review |
| **Describes** | [`HILD/process.md`](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/process.md) §2–§3 and the [scope topic](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/process/scope.md) on `main` at [`52e30f6`](https://github.com/Motor-Learning-Lab/HILD/tree/52e30f6590285e110babafddaf242f0e1624c9fe) |

## The idea

Before the agent starts any nontrivial piece of work, you and the agent agree in writing what that work is. The written agreement is the **scope**. It sets the limits of the agent's authority: what it may do, what it may not do, and how you will both know the work is finished. This is HILD's first outcome, "agreed authority": "work has an inspectable account of its goal, boundaries, success evidence and delegated autonomy" ([process L15-L16](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/process.md#L15-L16)).

In this repository a scope is a GitHub issue labelled `scope`, for example [scope #20](https://github.com/Motor-Learning-Lab/HILD/issues/20) ([scope topic L11-L14](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/process/scope.md#L11-L14)). HILD requires only that the agreement is written down where you can read it, approve it and find it again; a GitHub issue is the usual way ([process L42-L47](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/process.md#L42-L47)).

**Where the rules are.** What a scope authorizes is in the process itself: [§2](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/process.md#L49-L83) and [§3](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/process.md#L85-L136). How to write, approve and amend a scope issue is in the [scope topic file](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/process/scope.md), which the agent reads before doing any of those things.

## What a scope says

A scope agreement covers four questions ([scope topic L18-L21](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/process/scope.md#L18-L21)):

| Question | Section of the [scope template](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/templates/scope-issue.md) |
|---|---|
| **Goal:** what, and why | Goal |
| **Boundaries:** what is in and what is out | In scope, Out of scope |
| **Autonomy:** what the agent may do without asking again | Stopping points and autonomy |
| **Evidence:** how you will know it is done | Done when |

A **stopping point** is a place where the agent must ask before acting, for example before adding a dependency, creating a new directory, or doing something hard to reverse. The process lists the standing ones; a scope can lift particular ones for its own work, but only if it says so explicitly ([process L96-L101](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/process.md#L96-L101)).

## How a scope gets approved

1. **You and the agent talk it through.** The four questions describe the finished agreement. They are "**not four questions to ask in order**": the agent builds the answers from the conversation, offers what it knows, and reflects back the emerging agreement ([scope topic L21-L24](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/process/scope.md#L21-L24)). The process adds a general rule: when there is a good, reversible default, the agent recommends it rather than running a questionnaire ([process L149-L154](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/process.md#L149-L154)).
2. **The agent writes the issue, gives you the link, briefly says what it authorizes and excludes, and stops** ([scope topic L40-L43](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/process/scope.md#L40-L43)).
3. **You read the actual issue and approve it**, or ask for changes ([L43-L47](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/process/scope.md#L43-L47)).
4. **The approval is recorded on the issue before work starts.** Either you comment there, or the agent records what you said in chat, attributed to you and not written as its own approval ([L49-L53](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/process/scope.md#L49-L53)). [Scope #20's approval](https://github.com/Motor-Learning-Lab/HILD/issues/20#issuecomment-7068262692) is an example.

Step 3 is what matters: you approve the text the agent will work from, not your memory of the conversation. "A conversational agreement to a summary, including a brief 'OK' to proceed with scoping, is not approval of an unseen issue" ([L44-L46](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/process/scope.md#L44-L46)). Equally, "a 'yes' to *working on a scope* is not approval of the finished scope or permission to implement it" ([L24-L25](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/process/scope.md#L24-L25)).

Creating an issue, reviewing an installer preview and approving a PR are **different** decisions; none substitutes for scope approval ([L54-L55](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/process/scope.md#L54-L55)).

## Working inside a scope

- **Routine work needs no further permission:** reading, searching, local edits, running notebooks and tests, normal Git, and creating and commenting on issues and PRs within the scope ([process L93-L95](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/process.md#L93-L95)).
- **Stopping points still apply** unless the scope lifts them ([L96-L101](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/process.md#L96-L101)).
- **When the scope turns out to be wrong,** the agent stops and proposes a change. "The earlier approval does not extend to it, and a change is not approved because the agent recorded it" ([L102-L106](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/process.md#L102-L106)). The proposed change is linked to the original issue ([scope topic L59-L60](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/process/scope.md#L59-L60)), and a material amendment needs your approval again ([L52-L53](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/process/scope.md#L52-L53)).

**An approved scope authorizes the work, not its result** ([process L78-L79](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/process.md#L78-L79)). You still review and accept the finished change; see [[Concept-review-and-acceptance]].

## Independent work

You can explicitly tell the agent to work independently. It then keeps going past its ordinary stopping points instead of asking. The process sets out what that does and does not mean ([§3, L108-L132](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/process.md#L108-L132)):

- **Only an explicit mandate counts.** "A short 'OK' or a technical choice is not such a mandate" ([L112-L113](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/process.md#L112-L113)).
- **It authorizes continuing, not accepting.** Every choice the agent made on its own, and everything built on those choices, stays **provisional** until you work through it ([L113-L118](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/process.md#L113-L118)). Accepting a later result does not quietly approve the earlier choices it depends on.
- **The agent leaves a trail.** It records each deferred checkpoint, its choice, the affected commits and dependent work in the journal's *Permission points*, and shows them in the PR explanation and the next orientation. It presents any changed scope for your approval, and keeps the PR draft ([L120-L129](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/process.md#L120-L129)).
- **External effects are different.** Something irreversible on an outside system is not made safe by calling it provisional; it needs its own explicit authority ([L131-L132](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/process.md#L131-L132)).

## Easy to get wrong

- Starting work after a chat "yes", before the issue is approved.
- Letting the work drift beyond the issue instead of proposing an amendment.
- Treating an approved scope as an accepted result.
- Treating "OK, go ahead" as a mandate for independent work.

## Background

Decisions [0005](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/decisions/0005-conversational-scope-building.md) (scope through conversation), [0006](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/decisions/0006-scope-issue-approval-gate.md) (approve the actual issue) and [0008](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/decisions/0008-independent-work-and-human-acceptance.md) (independent work) record why these rules exist. 0008 modifies 0006 only for explicitly authorized independent work, and 0006 now opens with a notice saying so ([0006 L3](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/decisions/0006-scope-issue-approval-gate.md#L3)). For a researcher new to HILD, the [onboarding companion](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/.agents/skills/hild-scope/onboarding-scope.md) guides the first scope conversation ([scope topic L31-L36](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/process/scope.md#L31-L36)).

## Related pages

[[Concept-hild-in-brief]] · [[Concept-review-and-acceptance]] · [[Concept-durable-state]] · [[Process-skill-hild-scope]] · [[Guide-hild-in-an-hour]]
