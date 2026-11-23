| | |
|---|---|
| **Kind** | concept |
| **Status** | needs-review |
| **Describes** | [`HILD/process.md`](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/process.md) and its topic files in [`HILD/process/`](https://github.com/Motor-Learning-Lab/HILD/tree/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/process) on `main` at [`52e30f6`](https://github.com/Motor-Learning-Lab/HILD/tree/52e30f6590285e110babafddaf242f0e1624c9fe) |

## What this page is for

This is the entry page to the wiki. After reading it you should be able to say, in your own words:

1. what HILD is for, and the five things any HILD installation must achieve;
2. which parts of this repository are one way of achieving them (the "reference implementation") rather than the definition of HILD;
3. the path one piece of work takes, from agreement to merge;
4. how the process itself is laid out: a short core every session reads, and topic files read before particular activities.

The repository is authoritative; this page only restates it in plainer terms. Where it says "the process says", the link goes to the exact lines.

## What HILD is for

HILD keeps the researcher able to understand, direct, review and maintain a scientific software project while AI agents help write it. The process says HILD is "a **human-supervised development process** for AI-assisted scientific software, not a particular software package or GitHub workflow", and that its aim is "that the researcher stays fully on top of the project: what is being built, why, how it works, what has been checked, and what they understand less well" ([§1, L9-L13](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/process.md#L9-L13)).

## The five outcomes HILD requires

The process names five outcomes that make the process recognizable ([L13-L25](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/process.md#L13-L25)). In short:

| Outcome | What it means for you |
|---|---|
| **Agreed authority** | There is an inspectable account of the work's goal, boundaries, success evidence and what the agent may do alone. |
| **Inspectable change** | Proposed changes stay apart from accepted work until you can examine their purpose, effects and evidence. |
| **Meaningful review** | You decide whether to accept work, with explanation and evidence suited to the change. The agent never accepts or merges for you ([§3, L89-L90](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/process.md#L89-L90)). |
| **Recoverable state** | Goals, progress, decisions, tests and open questions survive beyond any one chat session. |
| **Researcher-confirmed understanding** | The agent proposes explanations and flags uncertainty; only you decide what you currently understand, and you may withdraw a confirmation ([§6, L212-L214](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/process.md#L212-L214)). |

*Example.* A chat that ends with "OK, go ahead" gives no inspectable record of the agreement and no recoverable state. The process says "a casual conversation without a reviewable record is **not** an equivalent" ([L45-L46](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/process.md#L45-L46)).

## What the reference implementation adds

The process lists the concrete tools it uses: "GitHub issues, Git branches, draft PRs, squash merges, agent skills, hooks, a plan, a journal and an understanding wiki are HILD's **reference implementation**: concrete, recommended ways to achieve those outcomes, not their definition" ([L27-L30](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/process.md#L27-L30)). Its conventions "remain binding until the researcher agrees to change them" ([L30-L31](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/process.md#L30-L31)).

Roughly, in the reference implementation:

| Outcome | Provided by |
|---|---|
| Agreed authority | A GitHub issue labelled `scope`, approved by you on the issue |
| Inspectable change | A branch and a draft pull request (PR) |
| Meaningful review | The PR explanation, reviewed on one of four tracks, then your squash merge |
| Recoverable state | `HILD/plan.md`, `HILD/journal/`, `HILD/decisions/` |
| Understanding | A GitHub wiki (this one) |

This table is my summary; the process does not give it as one table. Skills, scripts and hooks sit alongside as helpers for the agent. The process says "tools help carry out the process; none creates rules" ([§8, L266-L269](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/process.md#L266-L269)):

- A **skill** is a set of step-by-step instructions for the agent, for example how to turn repository facts into a short report.
- A **script** does mechanical work, such as collecting facts.
- A **hook** connects an event in a supported agent (for example "a session started") to an action, such as running a script. An agent without a hook can do the same work by following the skill by hand.

## Why the split matters

[Decision 0007](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/decisions/0007-process-vs-reference-implementation.md) records the reason. Describing the tools as HILD itself "can cause agents to treat an unavailable mechanism as a failed process—or improvise by dropping an essential human safeguard" ([L7](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/decisions/0007-process-vs-reference-implementation.md#L7)). It is `Accepted` and in effect ([L3](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/decisions/0007-process-vs-reference-implementation.md#L3)).

So when a mechanism is unavailable, the agent is to "explain **what function the mechanism serves**, work with the researcher on an equivalent way to provide that function, and record the agreed choice and its remaining limitations", and must not "silently substitute tools, weaken stopping points or claim equivalence without evidence" ([L42-L47](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/process.md#L42-L47)). The decision adds that a substitute must preserve authorization, durability, inspectability, human review and understanding ([0007 L28](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/decisions/0007-process-vs-reference-implementation.md#L28)).

*Example.* A different issue tracker could hold a scope, but only if you can read and approve that actual record and a later session can find the approval ([installation topic, L11-L13](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/process/installation.md#L11-L13)). A chat summary cannot.

Limits are stated too. "A procedure described here is not evidence that it has been installed or tested" ([L33-L38](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/process.md#L33-L38)), and the decision "does **not** implement or validate non-GitHub backends" ([0007 L51](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/decisions/0007-process-vs-reference-implementation.md#L51)). A binding convention is also not optional merely because it is not fundamental ([0007 L35-L36](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/decisions/0007-process-vs-reference-implementation.md#L35-L36)).

## The life of a piece of work, in one picture

The process draws the reference workflow like this ([§2, L55-L60](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/process.md#L55-L60)):

```
scope issue ─► branch + draft PR ─► work in small commits ─► explanation
     ─► researcher's review (appropriate track) ─► final cleanup
     ─► researcher's squash merge ─► final plan/journal update + agreed wiki pages
          (plan and journal also updated during work)
```

In words ([L62-L76](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/process.md#L62-L76)): you and the agent agree a scope, and you approve the written agreement itself. The agent works on a branch; a draft PR is the durable record of work in progress. It commits in small steps and keeps the plan and journal current at milestones. The PR explains the change as it now stands, with its evidence. You choose how deeply to review and whether to accept. Temporary material is removed, you squash-merge, and the plan, journal and agreed wiki pages record the result.

Two points the picture does not show:

- **Approving a scope authorizes the work; it does not accept its result** ([L78-L79](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/process.md#L78-L79)). Accepting the result is a separate decision, made at review.
- Small fixes and state updates may go straight to `main` only if you explicitly request or authorize that route; decision records never do ([L81-L83](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/process.md#L81-L83)).

Details: [[Concept-scope-agreements]], [[Concept-review-and-acceptance]].

## How the process is laid out

Since [PR #40](https://github.com/Motor-Learning-Lab/HILD/pull/40), the process has two layers ([decision 0012](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/decisions/0012-process-spine-and-topic-files.md), modified by [decision 0013](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/decisions/0013-narrow-spine-by-unprompted-need.md)):

- **The spine**, [`HILD/process.md`](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/process.md), in eight sections. Every session reads it first ([L3-L5](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/process.md#L3-L5)). It "says what is true and why".
- **Eight topic files** in [`HILD/process/`](https://github.com/Motor-Learning-Lab/HILD/tree/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/process), each read *before* the activity it names: scope issues, review, Git, the plan and journal, decision records, the understanding map, installation, and writing skills. The spine's last section lists them with their triggers ([§8, L283-L297](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/process.md#L283-L297)).

The test for what goes in the spine is whether an agent "could go wrong by not knowing it **at a moment when nothing it is doing would send it to look it up**" ([0013 L27](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/decisions/0013-narrow-spine-by-unprompted-need.md#L27)). *Example:* "the agent never merges" is in the spine, because an agent could be about to merge without ever thinking to check; the label and template for a scope issue are in `scope.md`, because the agent only needs them when it is already writing one.

## Where each kind of thing lives

The process gives each rule, format and procedure exactly one authoritative home; other places point to it and never restate it ([§8, L247-L249](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/process.md#L247-L249)). The defaults ([L251-L264](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/process.md#L251-L264)):

| What | Default home |
|---|---|
| Project aims, layout, coding, notebook and hygiene rules | the host project's `AGENTS.md` |
| How researcher and agent work together | `HILD/process.md` and its topic files in `HILD/process/` |
| Step-by-step agent procedures | `hild-*` skills in `.agents/skills/`, listed in `AGENTS.md` |
| Formats (scope, PR, journal, decision, wiki page) | `HILD/templates/` |
| Machinery, including scripts | `HILD/scripts/` |
| Agent-specific hooks | each agent's own configuration |
| Current goals, state and next steps | `HILD/plan.md` |
| What happened | `HILD/journal/` |
| Why we chose it | `HILD/decisions/` |
| Project terms | the host's glossary, if one exists |
| What you understand | the understanding map (here, the wiki) |
| What remains unvalidated or not well understood | the issue tracker |

These are defaults. An established project may record each location separately, and HILD does not move or duplicate files merely to install itself ([installation topic, L18-L21](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/process/installation.md#L18-L21)).

## Easy to get wrong

- Treating the GitHub steps as the definition of HILD. They are the tested, recommended implementation.
- Treating this wiki as a rule source. The process says the understanding map "is never authoritative" and "the repository is the source" ([§6, L219-L222](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/process.md#L219-L222)).
- Assuming a skill, script or hook works because it is described ([L33-L38](https://github.com/Motor-Learning-Lab/HILD/blob/52e30f6590285e110babafddaf242f0e1624c9fe/HILD/process.md#L33-L38)).
- Reading only the spine before an activity that has a topic file. The spine says what is true; the topic file says how to carry the activity out in line with it.

## Related pages

[[Concept-scope-agreements]] · [[Concept-review-and-acceptance]] · [[Concept-understanding-map]] · [[Concept-durable-state]] · [[Concept-session-orientation]] · [[Concept-platform-independence]] · [[Guide-hild-in-an-hour]]
