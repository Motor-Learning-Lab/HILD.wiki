| | |
|---|---|
| **Kind** | resource |
| **Status** | draft |
| **Describes** | Published skill-authoring guidance as read on 2026-11-21, for [scope #18](https://github.com/Motor-Learning-Lab/HILD/issues/18) step 1 |

## What this page is

HILD ships "skills": short instruction files (`SKILL.md`) that an agent loads when a task
matches. Three agents read them: Claude Code, OpenAI Codex and GitHub Copilot. This page
records what each vendor and the open standard currently say about *writing* such files,
which parts are shared and which are agent-specific, and what that means for HILD.

Everything below was read on the fetched page unless marked **(inferred)**. Pages were
fetched through a summarizing tool on 2026-11-21, and three key quotations (sources 1, 4 and 10) were checked a second time; where a page was cut off or a point was
not on the page, that is said. Dates are "date not shown" when the page showed none.

## Sources

| # | Source | Date | Accessed | Why it matters to HILD |
|---|---|---|---|---|
| 1 | [Skill authoring best practices](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices) (Anthropic) | not shown | 2026-11-21 | The most detailed authoring guide; the issue's starting source. Includes a checklist. |
| 2 | [Agent Skills (overview)](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview) (Anthropic) | not shown | 2026-11-21 | Defines the three loading levels and token figures. |
| 3 | [Equipping agents for the real world with Agent Skills](https://www.anthropic.com/engineering/equipping-agents-for-the-real-world-with-agent-skills) (Anthropic engineering blog) | 2025-10-16 | 2026-11-21 | Original design rationale; short authoring advice. |
| 4 | [Extend Claude with skills](https://code.claude.com/docs/en/skills) (Claude Code docs) | not shown | 2026-11-21 | Claude Code's discovery paths, extra frontmatter, limits. First 100,000 of 119,731 characters read; the last ~20,000 (end of the testing section) were not. |
| 5 | [Agent Skills specification](https://agentskills.io/specification) | not shown | 2026-11-21 | The open format all three agents say they follow. |
| 6 | [Best practices for skill creators](https://agentskills.io/skill-creation/best-practices.md), [Optimizing skill descriptions](https://agentskills.io/skill-creation/optimizing-descriptions.md), [Evaluating skill output quality](https://agentskills.io/skill-creation/evaluating-skills.md) (agentskills.io) | not shown | 2026-11-21 | Cross-agent authoring and testing method. |
| 7 | [Build Skills](https://learn.chatgpt.com/docs/build-skills) (OpenAI Codex docs; `developers.openai.com/codex/skills` returns a permanent redirect here) | not shown | 2026-11-21 | Codex discovery paths, context budget, `agents/openai.yaml`. |
| 8 | [About agent skills](https://docs.github.com/en/copilot/concepts/agents/about-agent-skills) and [Adding agent skills for Copilot](https://docs.github.com/en/copilot/how-tos/use-copilot-agents/coding-agent/create-skills) (GitHub Docs) | not shown | 2026-11-21 | Copilot discovery paths and frontmatter. Thin on authoring advice. |
| 9 | [Use Agent Skills in VS Code](https://code.visualstudio.com/docs/copilot/customization/agent-skills) | 2026-11-18 (shown at page foot) | 2026-11-21 | Copilot-in-VS Code limits on `name` and `description`. |
| 10 | Destefanis, [Authoring Agent Skills: A Software-Engineering Approach](https://arxiv.org/abs/2607.25032) (arXiv:2607.25032, a preprint) | submitted 2026-07-27 | 2026-11-21 | See "Credibility" below. |

**Credibility of source 10.** It is a preprint ("note") by a university author. It says
it has no original empirical study and builds on sources 1 and 5. I treat it as a
tidy restatement of sources 1 and 5, **not as independent evidence**, and cite it only
for its framing (skill = interface plus implementation; use a hook, not a skill, for
rules that must hold every time). I found other community guides in search results
(for example [Phil Schmid](https://www.philschmid.de/agent-skills-tips),
[Gemini CLI docs](https://geminicli.com/docs/cli/skills-best-practices/)) but did **not**
read them and do not rely on them.

**Not reached or not found:** the Copilot pages gave no authoring or size guidance
(the fetch said so explicitly); the Claude Code page's final ~20,000 characters; no
official Codex or Copilot page on *testing* skills was found.

## Guidance shared across agents

These points appear in the open specification and are repeated by at least two vendors.

**Frontmatter**
- Two required fields: `name` and `description` ([spec](https://agentskills.io/specification);
  [Claude](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices);
  [Codex](https://learn.chatgpt.com/docs/build-skills); [Copilot](https://docs.github.com/en/copilot/how-tos/use-copilot-agents/coding-agent/create-skills)).
- `name`: at most 64 characters; lowercase letters, digits and hyphens; the spec adds: no leading,
  trailing or doubled hyphen, and it **must match the parent directory name**. VS Code says
  a mismatch means the skill fails to load silently ([VS Code](https://code.visualstudio.com/docs/copilot/customization/agent-skills)).
- `description`: 1 to 1,024 characters; say **what the skill does and when to use it**.
- Optional: `license`, `compatibility` (at most 500 characters), `metadata` (string map),
  `allowed-tools` (experimental; support varies by agent).

**How descriptions drive discovery.** At startup an agent sees only each skill's name and
description (about 100 tokens per skill per [the overview](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview)).
The description "carries the entire burden of triggering"
([agentskills.io](https://agentskills.io/skill-creation/optimizing-descriptions.md)).
Put the key use case and trigger words first; Codex and Claude Code both shorten long
descriptions (see agent-specific). Describe user intent, not internal mechanics. The
same page warns that agents often skip a skill for a simple one-step task they can do
alone.

**Size and progressive disclosure.** Three levels: (1) name and description always loaded;
(2) the `SKILL.md` body loaded when the skill is chosen, "under 5,000 tokens recommended" and
**under 500 lines** ([spec](https://agentskills.io/specification),
[Claude best practices](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices),
[Claude Code](https://code.claude.com/docs/en/skills)); (3) bundled files (`references/`,
`scripts/`, `assets/`) loaded only when needed. Keep references **one level deep** from
`SKILL.md`, give long reference files (over 100 lines) a table of contents, and tell the agent
*when* to read each file ("read X if the API returns an error"), not just "see references/".
Scripts are run, not read, so only their output uses context.

**Say only what the agent does not already know.** "Does the agent get this wrong
without the instruction? If no, cut it." Both Anthropic and agentskills.io say so. Overlong
skills can hurt: the agent follows instructions that do not apply.

**Degrees of freedom.** Be loose where many approaches work and tasks vary; be exact
(specific command, "do not modify") where operations are fragile or order matters. Calibrate
each part of one skill separately. Give a default, not a menu of equal options.

**Workflows, checklists and feedback loops.** Number the steps; for long multi-step work give
a copyable checklist; add a validate-then-fix-then-repeat loop; for risky batch work, write a
plan, validate it, then execute. Put "gotchas" (facts that defy assumptions) in `SKILL.md` itself.

**Testing.** Build evaluations first, compare with and without the skill (or against the
previous version) in fresh sessions, read execution traces, and iterate. Test description
triggering separately: about 20 realistic prompts, half should-trigger and half near-miss
should-not, run about 3 times each, keep a held-out validation set
([evaluating](https://agentskills.io/skill-creation/evaluating-skills.md),
[optimizing descriptions](https://agentskills.io/skill-creation/optimizing-descriptions.md)).
Anthropic's checklist asks for at least three evaluations and tests on its smaller and
larger models; it also says there is "not currently a built-in way" to run evaluations.

**Consistency.** One term per concept; no time-sensitive statements (use an "old patterns"
section); forward slashes in paths; descriptive file names.

**Trust.** Treat third-party skills as installed software; read every bundled file. Anthropic
warns that skills fetching external URLs are riskier because the fetched content can change.

## Guidance specific to one agent

**Claude Code** ([docs](https://code.claude.com/docs/en/skills))
- Discovery: `.claude/skills/<name>/SKILL.md` (project), `~/.claude/skills/` (personal),
  nested subdirectories, plugins. The visible page text does not mention `.agents/skills`
  (but the unread tail could; not verified).
- Symlinked skill folders are followed; the skill loads once.
- `description` plus `when_to_use` are truncated at **1,536 characters** in the listing. Front-load.
- Extra frontmatter: `disable-model-invocation`, `user-invocable`, `paths`, `context: fork`,
  `hooks`, and others. Unknown keys are ignored in Claude Code, but **claude.ai uploads and the
  Skills API reject keys outside** `name`, `description`, `license`, `compatibility`, `metadata`, `allowed-tools`.
- Once invoked, a skill's text **stays in the conversation** every later turn, so write standing
  instructions. After compaction only the first 5,000 tokens of each recent skill are kept
  (25,000 shared).
- Anthropic-only naming rules: `name` may not contain `anthropic` or `claude`; gerund names
  (`processing-pdfs`) are suggested, not required. Descriptions must be **third person**.
- Testing: fresh-session comparison with the skill on and off; the `skill-creator` plugin and
  `claude plugin eval` automate it.

**OpenAI Codex** ([docs](https://learn.chatgpt.com/docs/build-skills))
- Discovery: `.agents/skills` in the current directory, each parent up to the repo root, and
  `$HOME/.agents/skills`; admin `/etc/codex/skills`; bundled system skills. Symlinked folders are followed.
- The initial skill list gets about **2% of the context window** (8,000 characters if unknown).
  With many skills, Codex **shortens descriptions first** and may omit skills with a warning.
- Optional `agents/openai.yaml`: display metadata and `policy.allow_implicit_invocation`
  (false means explicit `$skill` only).
- Advice: one job per skill; prefer instructions over scripts; imperative steps with explicit
  inputs and outputs; test trigger behaviour against the description. A bundled `skill-creator` skill exists.

**GitHub Copilot** ([concepts](https://docs.github.com/en/copilot/concepts/agents/about-agent-skills),
[how-to](https://docs.github.com/en/copilot/how-tos/use-copilot-agents/coding-agent/create-skills),
[VS Code](https://code.visualstudio.com/docs/copilot/customization/agent-skills))
- Project discovery: `.github/skills`, `.claude/skills` **or** `.agents/skills`. Personal:
  `~/.copilot/skills` or `~/.agents/skills`. Supported places vary by surface (cloud agent, CLI,
  VS Code, other IDEs); the docs say to check each surface.
- GitHub's pages give no size guidance. VS Code states the 64 and 1,024 character limits.
- Use custom instructions for guidance that applies to almost every task, skills for detail needed
  only sometimes. Pre-approve `shell` in `allowed-tools` only for trusted skills.
- A review-focused directory name such as `code-review` helps Copilot code review read a skill.
- VS Code notes one "Local" mode is deprecated with removal in February 2027; I did not
  establish what that changes for skill discovery.

## Conflicts and unverified points

1. **Description voice.** Anthropic: always third person, "Processes Excel files"; avoid "You can use this"
   ([Claude](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices)).
   agentskills.io: use **imperative** phrasing, "Use this skill when..."
   ([optimizing](https://agentskills.io/skill-creation/optimizing-descriptions.md)). Both
   examples put "what and when" in the description; they disagree on voice. No source tested the difference.
2. **Explain why, or not.** Claude Code: "State what to do rather than narrating how or why." agentskills.io: explaining
   *why* helps for flexible steps and works better than rigid "ALWAYS/NEVER". Anthropic: avoid
   explaining what the model already knows. Reconciling **(inferred)**: omit background the model
   knows; keep a short reason where a step looks arbitrary.
3. **Description cut-off.** Spec 1,024 characters; Claude Code listing 1,536 combined with `when_to_use`;
   Codex shortens by budget, not by a fixed number. A 1,024-character limit satisfies all three.
4. **Frontmatter portability.** Claude Code-only keys are fine in Claude Code, rejected by the Claude API
   and claude.ai upload. Whether Codex or Copilot ignore or reject unknown keys was **not stated** on the pages read.
5. **Names.** `name` must equal the directory name (spec, VS Code). Claude Code says name defaults to
   the directory name. The reserved words `anthropic` and `claude` are an Anthropic rule only. HILD's `hild-*` names pass all of these.
6. **Evidence quality.** The 500-line and 5,000-token figures are stated as recommendations
   ("optimal performance") with no data on the pages read.
7. **Which agent reads which folder.** Copilot reads `.claude/skills` and `.agents/skills`; Codex is documented for
   `.agents/skills` only; Claude Code for `.claude/skills` only (visible text). See
   [[Concept-symlinks-across-platforms]] and the scope #19 finding that Claude can be pointed at skills
   through `AGENTS.md` instead of a link.

## How it applies to HILD

These are implications, not an audit of any skill.

- **Skills hold procedure, rules stay in `process.md`.** This matches the sources: they ask for
  steps and stopping points, not background the model knows
  ([Anthropic](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices),
  [agentskills.io](https://agentskills.io/skill-creation/best-practices.md)). No source says how to
  avoid *duplicating project policy*; that is HILD's own rule. A short link to the rule's home is cheap
  and keeps the skill small.
- **Stopping points are "low freedom"** (fragile, order matters): write them exactly. Surrounding
  steps can be looser.
- **Descriptions are the discovery mechanism** across all three agents, so each `hild-*` description
  should say what the skill does, when to use it, and key trigger words, in under 1,024 characters.
- **Size.** Aim for `SKILL.md` under 500 lines; move long material to companion files linked
  directly from `SKILL.md` (one level), each with a stated "read this when". The three-file
  `hild-integrate` layout is already this shape; whether each file is reachable in one hop is for the audit.
- **Because a loaded skill stays in context** (Claude Code), long skills cost every later turn.
- **Portable frontmatter.** Keep to `name`, `description` (plus `license`, `compatibility`,
  `metadata` if wanted) so one file works in all three agents and in claude.ai uploads.
- **Explanation moves out.** "Why it works" material belongs in the wiki; keep short "why" only where a step looks arbitrary (conflict 2).
- **Testing is lightweight but available.** A description-trigger check (about 20 prompts, near-misses)
  is the one test the sources give for discovery; behaviour evals need a with/without comparison. Both may
  involve running agents and so need the researcher's permission under scope #18 (automated evaluations are out of scope without it).
- **Rules that must always hold belong in a hook or script, not a skill** (Destefanis preprint; **inferred**
  from the sources' "skills are judgment-dependent guidance", not tested).

## Does HILD need a skill-authoring skill?

**Evidence for "no":**
- Anthropic's own guide says: "Claude models handle the Skill format and structure natively. You don't need special
  system prompts or a "writing skills" skill to get Claude to help create Skills." ([best practices, Tip](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices)).
- HILD has seven skills and one maintainer-reviewer; the guidance fits on a checklist of about fifteen items, shorter than
  any one HILD skill. A new skill also costs a description in every session's startup list.
- The vendors' tools exist already: Codex bundles [`skill-creator`](https://learn.chatgpt.com/docs/build-skills);
  Anthropic publishes a [`skill-creator`](https://github.com/anthropics/skills/tree/main/skills/skill-creator)
  and a plugin ([Claude Code docs](https://code.claude.com/docs/en/skills)). These are for creating and
  evaluating new skills, and HILD's scope is tightening existing ones.
- What HILD adds beyond vendors is one rule: skills point to `process.md`. That is a review check,
  not a creation workflow.

**Evidence for "yes" (weaker):**
- The vendor skill-creators automate description testing and with/without evaluation; HILD has none of this
  and the researcher may want it later. They run agents, so they need approval (scope #18).
- Tool-specific quirks (conflicts 1, 3, 4) could be checked automatically.

**Recommendation.** No dedicated skill-authoring skill: put a short checklist (the points below) in
one authoritative place, add an audit step to `hild-digest` that checks size, frontmatter limits,
description quality and restated rules, and treat the vendors' `skill-creator` tools as optional, with the
researcher's permission, if HILD later wants automated trigger evaluation. Revisit if HILD grows beyond
roughly a dozen skills or if audits keep finding the same defects.

## Checkable points (candidate checklist)

- `name` matches the directory, at most 64 characters, lowercase letters, digits and single hyphens ([spec](https://agentskills.io/specification)).
- `description` is 1 to 1,024 characters and says what **and** when ([spec](https://agentskills.io/specification)).
- Key use case and trigger words come first in the description ([Codex](https://learn.chatgpt.com/docs/build-skills), [Claude Code](https://code.claude.com/docs/en/skills)).
- Description voice chosen once and used consistently (third person per Anthropic; imperative per agentskills.io; **conflict, HILD to decide**).
- `SKILL.md` body under 500 lines and about 5,000 tokens ([spec](https://agentskills.io/specification)).
- Frontmatter limited to portable keys ([Claude Code](https://code.claude.com/docs/en/skills)).
- Reference files link directly from `SKILL.md`, one level deep, each saying when to read it ([Anthropic](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices)).
- Reference files over 100 lines start with a table of contents (Anthropic).
- No explanation the model already knows; each paragraph earns its place (Anthropic, agentskills.io).
- Fragile steps and stopping points are exact; flexible steps are looser (both).
- Defaults rather than menus of options (both).
- Multi-step procedures have numbered steps, and a checklist or validation loop where errors are costly (both).
- Consistent terms; no dated statements; forward slashes (Anthropic).
- Standing instructions rather than one-time steps, since the text stays in context ([Claude Code](https://code.claude.com/docs/en/skills)).
- Description tested against about 20 realistic prompts including near-misses ([agentskills.io](https://agentskills.io/skill-creation/optimizing-descriptions.md)); needs permission to run.

## Related pages

[[Concept-symlinks-across-platforms]], [[Concept-platform-independence]].
