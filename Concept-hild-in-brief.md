| | |
|---|---|
| **Kind** | concept |
| **Status** | needs-review |
| **Describes** | [`HILD/process.md`](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/process.md) on `integration/scope-12` at [`0688ae8`](https://github.com/Motor-Learning-Lab/HILD/tree/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36) (not yet on `main`) |

## What this page is for

This is the entry page to the wiki. After reading it you should be able to say, in your own words:

1. what HILD is for, and the five things any HILD installation must achieve;
2. which parts of this repository are one way of achieving them (the "reference implementation") rather than the definition of HILD;
3. the path one piece of work takes, from agreement to merge.

The repository is authoritative; this page only restates it in plainer terms. Where it says "the process says", the link goes to the exact lines.

## What HILD is for

HILD keeps the researcher able to understand, direct, review and maintain a scientific software project while AI agents help write it. The process states the aim as: the human **reviewer** "stays fully on top of a scientific software project: what is being built, why, how it works, what has been checked, and what they understand less well" ([L5](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/process.md#L5)).

The process also says that HILD is "a human-supervised development process, not a particular software package or GitHub workflow" ([L9-L10](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/process.md#L9-L10)).

## The five outcomes HILD requires

The process names five outcomes that make the process recognizable ([L12-L29](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/process.md#L12-L29)). In short:

| Outcome | What it means for you |
|---|---|
| **Agreed authority** | Before supervised work starts, there is an inspectable record of the goal, boundaries, success evidence and what the agent may do alone, and you have approved it. |
| **Inspectable change** | Proposed changes stay apart from accepted work until you can examine their purpose, effects and evidence. |
| **Meaningful review** | You decide whether to accept work. The agent never accepts or merges for you. |
| **Recoverable state** | Goals, progress, decisions, tests and open questions survive beyond any one chat session. |
| **Researcher-confirmed understanding** | The agent proposes explanations and flags uncertainty; only you decide what you currently understand, and you may withdraw a confirmation. |

*Example.* A chat that ends with "OK, go ahead" gives no inspectable record of the agreement and no recoverable state. The process says a casual conversation without a reviewable record is not an equivalent replacement ([L54-L56](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/process.md#L54-L56)).

## What the reference implementation adds

The process lists the concrete tools it uses: "GitHub issues, Git branches, draft PRs, squash merges, agent skills, hooks, a plan, a journal and an understanding wiki are HILD's reference implementation". These are "concrete, recommended ways to achieve those outcomes—not the definition of the outcomes" ([L31-L34](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/process.md#L31-L34)).

Roughly, in the reference implementation:

| Outcome | Provided by |
|---|---|
| Agreed authority | A GitHub issue labelled `scope`, approved by you on the issue |
| Inspectable change | A branch and a draft pull request (PR) |
| Meaningful review | The PR explanation, reviewed on one of four tracks, then your squash merge |
| Recoverable state | `HILD/plan.md`, `HILD/journal/`, `HILD/decisions/` |
| Understanding | A GitHub wiki (this one) |

This table is my summary of where the process places each thing; the process does not give it as one table. Skills, scripts and hooks sit alongside as helpers for the agent, defined in the process ([L408-L420](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/process.md#L408-L420)):

- A **skill** is a set of written instructions for the agent, for example how to turn repository facts into a short report.
- A **script** does mechanical work, such as collecting facts. It is "not the source of process rules".
- A **hook** connects an event in a supported agent (for example "a session started") to an action, such as running a script.

## Why the split matters

[Decision 0007](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/decisions/0007-process-vs-reference-implementation.md) records the reason. Describing the tools as HILD itself "can cause agents to treat an unavailable mechanism as a failed process—or improvise by dropping an essential human safeguard" ([L7](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/decisions/0007-process-vs-reference-implementation.md#L7)).

So when a mechanism is unsuitable, the agent is to explain **what function it serves**, agree an equivalent with you, and record the departure ([decision L28](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/decisions/0007-process-vs-reference-implementation.md#L28); [process L49-L58](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/process.md#L49-L58)). The substitute must preserve authorization, durability, inspectability, human review and understanding.

*Example.* A different issue tracker could hold a scope, but only if you can read and approve that actual record and a later session can find the approval. A chat summary cannot.

Limits are stated too. Describing another implementation "does **not** claim it already works" ([L36-L37](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/process.md#L36-L37)), and the decision "does **not** implement or validate non-GitHub backends" ([L51](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/decisions/0007-process-vs-reference-implementation.md#L51)). A binding convention is also not optional merely because it is not fundamental ([L35-L36](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/decisions/0007-process-vs-reference-implementation.md#L35-L36)). The decision file still says "Proposed" ([L3](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/decisions/0007-process-vs-reference-implementation.md#L3)), although the researcher [approved it on PR #13](https://github.com/Motor-Learning-Lab/HILD/pull/13#issuecomment-6422857797). By agreement, its status changes to `Accepted` when the integration branch reaches `main`.

## The life of a piece of work, in one picture

The process draws the reference workflow like this ([L92-L97](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/process.md#L92-L97)):

```
scope issue ─► branch + draft PR ─► work in small commits ─► explanation
     ─► human review (appropriate track) ─► final cleanup ─► human squash merge
     ─► final plan/journal update + agreed wiki pages
```

In words ([L99-L128](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/process.md#L99-L128)): you and the agent agree a scope, and you approve it on the issue. The agent works on a branch and opens a draft PR at the first push. It commits in small steps and records milestones in the plan and journal. It writes the PR description as a layered explanation. You review at a depth you choose. The last commit removes temporary material, you squash-merge, and the agent finishes the records and drafts the agreed wiki pages.

Small fixes may go straight to `main` if you explicitly allow it; decision records never do ([L130-L133](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/process.md#L130-L133)). Details: [[Concept-scope-agreements]], [[Concept-review-and-acceptance]].

## Where each kind of thing lives

The process gives each thing one authoritative home, and says other places point to it rather than restate it ([L377-L379](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/process.md#L377-L379)). The defaults ([L381-L394](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/process.md#L381-L394)):

| What | Default home |
|---|---|
| Project aims, layout, coding rules | the host project's `AGENTS.md` |
| How reviewer and agent work together | `HILD/process.md` |
| Step-by-step agent procedures | `hild-*` skills |
| Formats (scope, PR, journal, decision, wiki page) | `HILD/templates/` |
| Scripts | `HILD/scripts/` |
| Current goals and next steps | `HILD/plan.md` |
| What happened | `HILD/journal/` |
| Why we chose it | `HILD/decisions/` |
| What you understand | the understanding map (here, the wiki) |

These are defaults. An established project may configure each location separately, and the process says not to move or duplicate files merely to install HILD ([L64-L66](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/process.md#L64-L66)).

## Easy to get wrong

- Treating the GitHub steps as the definition of HILD. They are the tested, recommended implementation.
- Treating this wiki as a rule source. The process says the understanding map "is never authoritative" ([L316-L317](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/process.md#L316-L317)); the repository is the source.
- Assuming a skill, script or hook works because it is described. The process says a described procedure "is not evidence it has been installed or tested" ([L72-L74](https://github.com/Motor-Learning-Lab/HILD/blob/0688ae84a0efb3060bfcd2d6ca31d6718f0e0b36/HILD/process.md#L72-L74)).

## Related pages

[[Concept-scope-agreements]] · [[Concept-review-and-acceptance]] · [[Concept-understanding-map]] · [[Concept-durable-state]] · [[Concept-session-orientation]] · [[Concept-platform-independence]] · [[Guide-hild-in-an-hour]]
