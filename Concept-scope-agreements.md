| | |
|---|---|
| **Kind** | concept |
| **Status** | needs-revision |
| **Describes** | [`HILD/process.md`](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/process.md) on `integration/scope-12` at [`0688ae8`](https://github.com/Motor-Learning-Lab/HILD/tree/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36) (not yet on `main`) |

## The idea

Before the agent starts any nontrivial piece of work, you and the agent agree in writing what that work is. The written agreement is the **scope**. It sets the limits of the agent's authority: what it may do, what it may not do, and how you will both know the work is finished ([process L137-L143](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/process.md#L137-L143)).

In this repository a scope is a GitHub issue labelled `scope`, for example [scope #20](https://github.com/Motor-Learning-Lab/HILD/issues/20). HILD requires only that the agreement is written down where you can read it, approve it and find it again; a GitHub issue is the usual way ([L49-L58](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/process.md#L49-L58)).

## What a scope says

| Question | Section of the [scope template](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/templates/scope-issue.md) |
|---|---|
| **Goal:** what, and why | Goal |
| **Boundaries:** what is in and what is out | In scope, Out of scope |
| **Autonomy:** what the agent may do without asking again | Stopping points and autonomy |
| **Evidence:** how you will know it is done | Done when |

A **stopping point** is a place where the agent must ask before acting, for example before adding a dependency. A scope can lift particular stopping points for its own work ([L554-L561](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/process.md#L554-L561)).

## How a scope gets approved

1. **You and the agent talk it through.** The four questions above describe the finished agreement. They are not a form to fill in. The agent builds the answers from the conversation and recommends sensible defaults rather than listing every option ([L180-L196](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/process.md#L180-L196)).
2. **The agent writes the issue, gives you the link, and stops.**
3. **You read the actual issue and approve it**, or ask for changes ([L150-L157](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/process.md#L150-L157)).
4. **The approval is recorded on the issue.** Either you comment there, or the agent quotes what you said in chat and attributes it to you ([L159-L163](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/process.md#L159-L163)). [Scope #20's approval](https://github.com/Motor-Learning-Lab/HILD/issues/20#issuecomment-7068262692) is an example.

Step 3 is what matters: you approve the text the agent will work from, not your memory of the conversation. Saying "OK" to a summary in chat is not approval of an issue you have not seen.

## Working inside a scope

- **Inside the scope:** the agent may go ahead without asking. That covers reading, editing, running tests, ordinary Git, and commenting on issues and pull requests ([L554-L556](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/process.md#L554-L556)).
- **Outside the scope:** the agent stops and asks.
- **When the scope turns out to be wrong:** the agent proposes a change to the issue. A material change needs your approval again ([L167-L175](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/process.md#L167-L175)).

An approved scope authorizes the work, not its result. You still review and accept the finished change; see [[Concept-review-and-acceptance]].

**Independent work.** You can explicitly tell the agent to work independently. It then passes its usual stopping points instead of asking. It records each one in the journal and presents those choices for your approval afterwards; nothing it did that way counts as accepted until you approve it ([L169-L173](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/process.md#L169-L173), [L541-L565](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/process.md#L541-L565)).

## Easy to get wrong

- Starting work after a chat "yes", before the issue is approved.
- Letting the work drift beyond the issue instead of proposing an amendment.
- Treating an approved scope as an accepted result.

## Background

Decisions [0005](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/decisions/0005-conversational-scope-building.md) (scope through conversation), [0006](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/decisions/0006-scope-issue-approval-gate.md) (approve the actual issue) and [0008](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/decisions/0008-independent-work-and-human-acceptance.md) (independent work) record why these rules exist.

## Related pages

[[Concept-hild-in-brief]] · [[Concept-review-and-acceptance]] · [[Concept-durable-state]] · [[Process-skill-hild-scope]] · [[Guide-hild-in-an-hour]]
