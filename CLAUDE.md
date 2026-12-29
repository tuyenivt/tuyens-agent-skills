# CLAUDE.md

Guidance for Claude Code working in this repository.

## Overview

A **Claude Code plugin marketplace repository** - agent skills and agents for Claude Code and Codex, organized by tech stack. Contains only Markdown skill definitions (`.md`); no application code, no build scripts, no test runners.

## Repository Structure

```
plugins/
  core/          # Stack-agnostic skills (required by all other plugins)
  architecture/  # Stack-agnostic requirements analysis, architecture design, reviewer-calibrated design briefs, stakeholder briefs, re-architecture, task breakdown, incident response, and security signal triage
  java/          # Java 21+ / Spring Boot 4.0+
  python/        # Python 3.11+ / FastAPI (primary), Django (secondary)
  ruby/          # Ruby 3.4+ / Ruby on Rails 8.1+ / MySQL 8.0 - Sidekiq or Solid Queue, Solid Cache, Solid Cable
  node/          # Node.js/TypeScript, NestJS (primary), Express (secondary)
  go/            # Go 1.25+ / Gin / GORM+sqlx
  rust/          # Rust 1.94+ / Tokio / Axum / sqlx
  react/         # React 19 / Next.js 16 App Router / TypeScript - fullstack
  unity/         # Unity 6.3 LTS 2D games / C# - engine-free rules core, URP 2D, UI Toolkit
  flutter/       # Flutter / Dart 3 client apps - Riverpod, go_router, Dio, Drift
  domain-kb/     # Unlisted (see below) - domain knowledge base for taking over an existing system: sync, explain, ask, plus a local multi-service dev environment (devenv)
```

Each plugin folder has a `README.md`, except `plugins/domain-kb`, which is unlisted: no `README.md`, no row in the root `README.md`, no usage guide anywhere; its `plugin.json` and `marketplace.json` entries carry one generic line. Never add any of these. Each skill lives in its own directory as `SKILL.md`. Agent files are plain Markdown in `plugins/<stack>/agents/`.

`core` is required by all other plugins.

**Plugin dependency rule: every plugin depends only on `core`, nothing else.** A plugin is installed with `core` and itself - never alongside another stack or domain plugin - so no plugin may reference skills, agents, or slash commands from a sibling plugin (a stack plugin must not point at `architecture`, `core` must not point at `architecture`, and so on). Cross-references like that never resolve at install time and must not be authored. Shared behavior belongs in `core`; if two plugins need the same atomic, it lives in `core` (see Skill Placement). The only permitted upward reference is any plugin -> `core`.

## Skill File Format

```yaml
---
name: skill-name
description: Short description shown in skill picker
metadata:
  category: backend
  tags: [tag1, tag2]
  type: workflow # only for task-* workflow skills
user-invocable: true # false = atomic skill, hidden from slash menu
---
```

- **Workflow skills** (`task-*`, `user-invocable: true`): user-facing slash commands that orchestrate atomic skills end-to-end.
- **Atomic skills** (`user-invocable: false`): focused single-concern patterns, composed via `Use skill: <name>` directives in Markdown bodies.

**Naming.** Workflow skills are prefixed `task-` (e.g., `task-spring-implement`). Atomic skills use `<framework>-<concern>` (e.g., `spring-jpa-performance`).

**Stack adaptation.** `stack-detect` reads the consuming project's `CLAUDE.md` for a `## Tech Stack` section (key-value pairs like `Language:`, `Framework:`, `Database:`). This is how skills adapt output to different ecosystems.

**House-format adaptation.** `design-reference-pattern` reads the same file for a `## Design Docs` section (`Template:`, `Reference:`, `Approver:`, `Tool:`) pointing at a company design template or an approved prior design. Same key-value shape as `## Tech Stack` and the same narrow-read rule. It governs a document's headings, order, and metadata slots - never the content a workflow requires, which maps into a house section or is appended, and is never dropped.

## Skill Placement

A skill belongs in `core` when **all** hold:

1. It is atomic (`user-invocable: false`), not a workflow.
2. It is needed by two or more other plugins, OR is needed by a `core` workflow. Because no plugin may reference a sibling (see the Plugin dependency rule), a skill shared by multiple plugins must live in `core` - that is the only place all of them can reach it.
3. It is stack-agnostic.
4. It does not encode a single plugin's domain identity (ADRs, release plans, incident response, and postmortems are architecture's).

Workflow skills stay in their domain plugin. Skills are resolved by name, not path, so moving a skill is a directory rename - `Use skill: <name>` references continue to work, provided both skills ship in the same installed plugin set (in practice: the referencing plugin and `core`).

## Environment

- **Shell:** Git Bash on Windows. Use Unix commands (`mv`, `cp`, `mkdir -p`, forward slashes). No PowerShell or CMD.
- **Git: read-only.** Run only read operations (`git log`, `git diff`, `git status`, `git blame`). Never run state-changing git commands - the user manages all commits and branches.

## Writing Conventions

- Use `-` (hyphen-minus). Never `—` or `–` (em/en dash) in any Markdown file.
- **Enum pipes inside a Markdown table cell are escaped.** A template row like `| {Critical | Major | Minor} |` splits into more cells than the header has, so the emitted table renders misaligned and the enum truncates to its first value. Write `\|` inside table cells; leave bare `|` in fenced blocks and prose, where it is not a delimiter. This is the same authoring-invisible class as the field-block rule below - the template looks right inside its display fence and only breaks once emitted.
- **Field blocks in output templates never stack bare lines.** Consecutive `Label: value` lines with no blank line and no bullet marker are one paragraph in Markdown - VS Code and GitHub join them into a single line. The templates render fine inside their display fence and collapse only in the emitted document, so the defect is invisible at authoring time. Separate the fields with blank lines; use `- ` bullets instead for a report or design-doc header block (`## Summary`, `## <Stack> <Lens> Review Summary`). Blank lines change no line text, so they are safe in blocks a caller parses by line prefix; bullets are not - confine them to blocks nothing parses.
- **Brace annotations inside a fenced template are authoring notes, never emitted.** `{when at least one finding}` after a section heading, `{instead, when none: one sentence}` on its alternative, `{only when round > 1}` on a conditional line, and `{ (assumed)}` optional suffixes tell the writer when a line exists; the emitted document never contains them. Two sibling headings annotated this way are an alternation: exactly one is emitted. A condition never sits inside an emitted slot's braces (`{channel}` is a slot; `{when a cycle exists}` on the same line is not) - keep conditions on the heading or in the prose above the fence.
- **The stack-detect block is an input, never part of a consuming skill's deliverable.** A consumer surfaces the stack only through its own `**Stack:**` or `**Engine:**` slot; a consumer with neither emits nothing from it. Every atomic that adapts by engine carries an `**Engine:**` line so the detection has a home.
- **A fence that ships a pattern imports every library name it uses, and some fence in the skill defines every project-local name.** A fence that calls `Celery(...)`, `create_async_engine(...)` or `MinValueValidator(...)` with no import anywhere in the skill raises `NameError` when pasted, and the fact pass flags it on every pass. One import line per name, placed in the fence that introduces it; later fences in the same skill may rely on it. A review lens's bad/good fragment defines the project-local names it introduces (`T = TypeVar("T")`, a custom exception) and leaves library imports implied. Models carry every attribute a later fence reads or inserts.

## Behavioral Principles

How Claude reasons and acts in this repo, in addition to the technical rules above.

- **Think before acting.** State assumptions before editing. If a request has multiple interpretations, present them. Read a skill before editing it; confirm referenced skills exist; count before claiming a number.
- **Minimum change, surgical scope.** Make the smallest edit that satisfies the request. Don't reformat untouched files, bump unrelated versions, or improve adjacent skills. Match existing conventions even if you'd do them differently.
- **Surface confusion, don't paper over it.** When skills contradict, frontmatter is missing, a `Use skill:` target doesn't exist, or versions disagree across `plugin.json`/`marketplace.json` - stop and name it. Don't silently pick a side.
- **Present tradeoffs.** When multiple viable approaches exist (atomic vs. workflow, new skill vs. extension), state the options and tradeoff. A default is fine; the alternative must be named.
- **Push back when the user is likely wrong.** If a request would break a documented convention (skipping the Post-Change Checklist, mixing workflow steps into an atomic skill, em dashes), say so before acting.
- **Verify after editing.** Re-read the changed section, check cross-references resolve, confirm the Post-Change Checklist is addressed. Work isn't done until verified.

## Adding a New Skill

1. Create `plugins/<stack>/skills/<skill-name>/SKILL.md` with the frontmatter above.
2. Workflow skills: prefix `task-`, set `user-invocable: true`, `type: workflow`. Atomic skills: set `user-invocable: false`.
3. Write the body following the standards below.
4. Update the plugin's `README.md` skill table.

### Composition Contracts

- **Workflow skills must load `Use skill: behavioral-principles` as Step 1**, before any other delegation including `stack-detect`. Universal and unconditional - the behavioral rules must be in effect for every subsequent step.
- Workflows that adapt output to the project's stack load `Use skill: stack-detect` immediately after behavioral-principles, as Step 2 (the shipped convention in core and stack routers). Workflows that don't depend on stack skip it entirely, as do stack-independent branches within a workflow; a branch that needs only the database engine still runs it for that field (`task-migrate-architecture`, Shape: Schema).
- Atomic skills that consume `stack-detect` output declare it at the top of the body with a blockquote: `> Load `Use skill: stack-detect` first to determine the project stack.` The consuming workflow loads `stack-detect`, not the atomic skill itself.
- **A review workflow that increments `round` must also reconcile, and must project its report into the parser's shape first.** `review-prior-findings-reconcile` parses a `## High-Impact Findings` section containing one `### [<Label>] <file:line>` heading per finding followed by an `Issue:` line. A scoped lens whose own Output Format differs (`## Findings` with severity sub-headings, a `- **Location:**` bullet) gets an empty table and the note `Prior report has no High-Impact Findings section; nothing reconciled` - so every prior finding is silently dropped while the checkpoint chain still looks healthy. Pass a projection, not the raw body, and pass `head_sha` and `base_ref` with it. The same workflow needs a same-SHA no-op gate placed *before* it reads any surface, or an unchanged head pays for a full review that is then discarded. This has recurred in the core, java, ruby and react passes; it is invisible to a round-1 eval because nothing reconciles on round 1. The projected heading is the bare `file:line` prefix of the Location line, followed by annotations as separate `_(...)_` groups: verify's combined `_(pre-existing; newly reachable via ...)_` splits into `_(pre-existing)_ _(newly reachable via ...)_`, and a carried finding adds `_(carried from round <N>)_` - reconcile matches `_(pre-existing)_` exactly, so a merged group silently marks an untouched prior finding `Addressed`. For the same reason a finding published on a file the round's name-status does not list carries `_(pre-existing)_`, written first, when verify gave it no group opening `pre-existing` (an `Unverified` row gets no attribution); add it at publish time, never in the projection, where it would turn a genuinely reverted finding `Still open`. Lens round gates pass `report_type` to `review-precondition-check` and read `report_path` / `prior_checkpoint` from its handle; they never re-derive the checkpoint filename.

### Skill Content Standards

#### Description (frontmatter)

- **Hard cap 150 chars; aim for 100-140.** Descriptions load on every session and trigger `/doctor` truncation past ~1% of the context window.
- **Keyword-dense, not prose.** Lead with a verb (Review/Plan/Detect), pack identifying tokens (framework names, key tools, problem space). The skill picker matches on this text - make it trigger-accurate.
- **Positive framing only.** Describe what the skill does. Move "when not to use", phase enumerations, and anti-pattern walls into the body's `When to Use` / `Patterns` sections.

#### Required Body Sections

**Workflow skills** (`task-*`):

| Section           | Purpose                                                                  |
| ----------------- | ------------------------------------------------------------------------ |
| **When to Use**   | Scope, constraints, when NOT to use                                      |
| **Workflow**      | Numbered steps with `Use skill:` delegations to atomic skills            |
| **Output Format** | Template showing the expected deliverable                                |
| **Self-Check**    | Checkbox list aligned 1:1 with workflow steps                            |
| **Avoid**         | Anti-patterns and common mistakes                                        |

**Atomic skills:**

| Section           | Purpose                                                |
| ----------------- | ------------------------------------------------------ |
| **When to Use**   | Usage scope                                            |
| **Rules**         | Non-negotiable constraints                             |
| **Patterns**      | Detailed guidance with bad/good code pairs             |
| **Output Format** | Structured contract that consuming workflows parse     |
| **Avoid**         | Domain-specific anti-patterns                          |

#### Content Quality Rules

- **Output format is a contract.** Use exact field names and value enums (e.g., `Blast Radius: {Narrow | Moderate | Wide | Critical}`) - workflow skills parse this.
- **Self-check matches workflow steps 1:1.** No checks for steps that don't exist.
- **Bad/good code pairs.** Show the mistake then the fix, both with brief explanation.
- **Tables for decision support** (depth levels, scope options, classification).
- **Handle missing input, unknown stack, partial information explicitly.** Don't fail silently.
- **Workflows compose every relevant atomic skill** via `Use skill:`.
- **Consistent depth across stacks.** Equivalent skills (Python vs. Java) cover the same categories.

#### Match the Form to the Failure

Before writing a rule, classify the failure it fixes. The form must match, or the rule underperforms - a prohibition aimed at a shaping failure measurably produces *more* of the unwanted output than saying nothing at all.

| Failure being fixed                                             | Right form                                                          | Wrong form                                     |
| --------------------------------------------------------------- | ------------------------------------------------------------------- | ---------------------------------------------- |
| Agent knows the rule, skips it under pressure                    | Prohibition in `Rules` / `Avoid`                                    | Soft guidance ("prefer...", "consider...")     |
| Output has the wrong shape (malformed, bloated, verdict buried)  | Positive recipe in `Output Format` - state what the output **is**, in order | Prohibition list ("don't restate", "never...") |
| A required element is missing                                    | A required slot in the `Output Format` template                     | Prose reminder near the template               |
| Behavior should vary by situation                                | Conditional keyed to something the agent can observe                | Unconditional rule plus exemption clauses      |

**Routing rule.** Discipline failures go to `Rules` and `Avoid`. Shape failures go to `Output Format` as a positive contract - never to `Avoid`. This repo's recurring defects (enum truncation, missing writer fields, atomic-delegation dead ends, envelope conflicts) are shape failures; adding another `Avoid` bullet does not fix them.

Two corollaries, both of which cost more than they look:

- **No nuance clauses.** "Don't X unless it matters" reopens the negotiation. A single nuance clause appended to a working recipe degrades it from consistent to noisy.
- **Exemption clauses don't scope.** "This limit doesn't apply to code blocks" still suppresses code blocks. Write the conditional as a predicate instead.

Bad - a nine-item denylist for what is one enum rule:

```
## Avoid
- Emitting `[Question]`, `[Suggestion]`, `[Consider]`, `[Nit]`, `[Nitpick]`, or `[Praise]` labels
```

Good - the same rule as a contract, in `Output Format`:

```
## Output Format
Every finding carries exactly one label: `[Must]` or `[Recommend]`. No other label is written.
```

This is a forward-looking convention. Retrofit opportunistically, when a skill is open for another reason.

#### Dual-Mode Output Formats

An atomic whose `When to Use` covers both authoring and reviewing needs both shapes, or the review deliverable is invented per run. State the split in one sentence above the template:

```
When authoring, emit this block plus the code it describes. When reviewing, the consuming
workflow owns the finding envelope (label, severity, `file:line`; invoked standalone, order
`[Must]` first and label each finding `[Must]` when it risks incorrect behaviour, data loss,
or a security hole, `[Recommend]` otherwise); emit this block as the target state and one
finding per deviation from it.
```

The standalone clause is load-bearing: without it a directly-invoked atomic has no envelope at all, and every run picks a different one. Templates whose slots only make sense while authoring (`Change: {what was applied}`) get a review reading in the same sentence.

#### Authoring for Token Efficiency

Skills load into context on every invocation - longer is not better. Optimize up front so skills ship close to their post-eval state.

- **Rewrite, don't patch.** Layered patches accumulate ambiguity. When a section grows unclear, rewrite it.
- **Abstract, don't accumulate.** Three rules saying variations of the same thing collapse to one. Specific cases live in `Patterns`, not `Rules`.
- **Micro-examples beat large examples.** A 3-5 line bad/good pair clarifies more than a 30-line scenario. Keep examples only when they clarify behavior, define output structure, or show a non-obvious convention.
- **No duplication.** Each rule appears once. If it overlaps with `behavioral-principles` or another atomic skill, delete the local copy and let composition handle it.
- **Cut filler.** Drop "this skill helps you...", restated frontmatter, repeated motivation, procedural narration. Every sentence adds new information.
- **No hedging.** Skills are contracts - state the rule or omit it. No "you might want to consider...".
- **Halve any section that doesn't lose meaning when halved.**
- **Don't add unless necessary.** Default to simplify/compress/generalize over append.

## Adding a New Agent

1. Create `plugins/<stack>/agents/<agent-name>.md` with the frontmatter below.
2. Update the plugin's `README.md` agents table.

```yaml
---
name: <stack>-<role>                              # required: kebab-case, matches filename
description: Short description                    # required: shown in agent picker
category: quality | engineering | planning | ops  # optional but encouraged
tools: Read, Write, Edit, Bash, Glob, Grep        # optional: restrict tools
---
```

Only `name` and `description` are required; include the others when they meaningfully constrain the agent. A `tools:` list is the whole grant: an agent that runs workflows or loads skills lists `Skill`, and one that spawns subagents (a tech lead's review umbrella) lists `Agent`.

Stack agent roles are a run-time contract: `-engineer`, `-tech-lead`, `-security-engineer`, `-performance-engineer`, `-observability-engineer`, `-reliability-engineer`, all after one shared prefix per plugin (`rails-`, `java-`; workflow prefixes such as `spring` may differ). At least one of the tech lead and engineer descriptions names the stack's framework, and neither names a language but the stack's own. Workflows outside the stack find an installed stack's agents by the framework in those two descriptions, or, on a backend stack neither names, by the language in the engineer's, then take every role under the same prefix and the skills of the same plugin, so renaming a suffix, splitting the prefix, or dropping the framework or language from a description falls back silently.

## Post-Change Checklist

After any change to plugin content (skills, agents, structure, conventions) - **excluding changes that only touch `CLAUDE.md` or `README.md`**:

1. **`CLAUDE.md`** - update if structure, conventions, naming, design principles, or workflow guidance changed.
2. **Root `README.md` and affected plugin `README.md`** - reflect added/removed/renamed skills or agents. `plugins/domain-kb` is exempt: it is unlisted and has neither.
