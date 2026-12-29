# Tuyen's Plugins Directory

Single marketplace repository for Claude Code plugins: `architecture`, `java`, `python`, `ruby`, `node`, `go`, `rust`, `react`, `unity`, and `flutter`.

## Recommended: Project-Scoped Installation

**Install at the project (repo) level, not at the user level.**

Each project should only load the skills it actually needs. Installing all plugins globally at user scope unnecessarily bloats every Claude Code session with skills for stacks you're not using, wasting context window space and making the skill picker noisy.

The right pattern: **one marketplace add per machine, then per-project plugin installs.**

### Step 1 - Add the marketplace once (user scope, done once per machine)

```bash
claude plugin marketplace add tuyenivt/tuyens-agent-skills
```

### Step 2 - Install only the relevant plugins inside each project (project scope)

Run these commands from your project root. Claude Code will store the selection in the project's local settings, so only those skills load when you open that project.

**Java / Spring Boot project:**

```bash
claude plugin install core@tuyens-agent-skills --scope project
claude plugin install java@tuyens-agent-skills --scope project
```

**Python / FastAPI or Django project:**

```bash
claude plugin install core@tuyens-agent-skills --scope project
claude plugin install python@tuyens-agent-skills --scope project
```

**Ruby on Rails project:**

```bash
claude plugin install core@tuyens-agent-skills --scope project
claude plugin install ruby@tuyens-agent-skills --scope project
```

**Node.js / TypeScript project:**

```bash
claude plugin install core@tuyens-agent-skills --scope project
claude plugin install node@tuyens-agent-skills --scope project
```

**Go project:**

```bash
claude plugin install core@tuyens-agent-skills --scope project
claude plugin install go@tuyens-agent-skills --scope project
```

**Rust project:**

```bash
claude plugin install core@tuyens-agent-skills --scope project
claude plugin install rust@tuyens-agent-skills --scope project
```

**React / Next.js project:**

```bash
claude plugin install core@tuyens-agent-skills --scope project
claude plugin install react@tuyens-agent-skills --scope project
```

**Unity 2D game project:**

```bash
claude plugin install core@tuyens-agent-skills --scope project
claude plugin install unity@tuyens-agent-skills --scope project
```

**Flutter / Dart app project:**

```bash
claude plugin install core@tuyens-agent-skills --scope project
claude plugin install flutter@tuyens-agent-skills --scope project
```

**Architecture, delivery, and incident-response project:**

```bash
claude plugin install core@tuyens-agent-skills --scope project
claude plugin install architecture@tuyens-agent-skills --scope project
```

> `core` is always required - it provides the stack-agnostic workflow and governance skills used by all other plugins.

## How Skills Work

Each plugin contains two types of skills:

- **Workflow skills** (`task-*`, `user-invocable: true`): End-to-end task flows invoked as slash commands (e.g., `/task-code-review`). These are the skills you interact with directly.
- **Atomic skills** (`user-invocable: false`): Focused, single-concern patterns that are hidden from the slash menu. They are composed automatically by workflow skills or triggered by your prompt - you never call them directly.

> Use only workflow skills (`task-*`) as slash commands. Atomic skills run behind the scenes.

## Which Skill Do I Use?

Quick routing guide across all plugins. Find your intent and pick the right skill.

### Core Skills (all stacks)

```
I want to...
  review code (PR / AI-gen)               -> /task-code-review
  check a PRD against the current system  -> /task-analyze-requirements [architecture]
  break a design into tasks / review one  -> /task-breakdown-design [architecture]
  design/review system, API, diagrams     -> /task-design-architecture [architecture]
  get an epic approved (2-page brief)     -> /task-design-brief [architecture]
  tell stakeholders what a design changes -> /task-design-stakeholder-brief [architecture]
  create a PR description                 -> /task-pr-create
  triage an alert / on-call ticket        -> /task-oncall-triage [architecture]
  onboard to a codebase                   -> /task-onboard
  plan a migration (decompose / consolidate /
    modernize / schema change)             -> /task-migrate-architecture [architecture]
  assess risk on a PR / change            -> /task-code-review
  check for security issues               -> /task-code-review-security
  check for performance issues            -> /task-code-review-perf
  check for observability gaps            -> /task-code-review-observability
  check for reliability gaps              -> /task-code-review-reliability
  assess a version upgrade                -> /task-dependency-upgrade [architecture]
```

### Stack-Specific Skills (language plugins)

```
Java / Spring Boot (plugin: java)
  implement a new feature              -> /task-spring-implement
  staff-level code review              -> /task-spring-review
  performance review                   -> /task-spring-review-perf
  security review                      -> /task-spring-review-security
  observability review                 -> /task-spring-review-observability
  reliability review                   -> /task-spring-review-reliability
  test strategy / scaffolds            -> /task-spring-test

Python / FastAPI / Django (plugin: python)
  implement a new feature              -> /task-python-implement
  staff-level code review              -> /task-python-review
  performance review                   -> /task-python-review-perf
  security review                      -> /task-python-review-security
  observability review                 -> /task-python-review-observability
  reliability review                   -> /task-python-review-reliability
  test strategy / scaffolds            -> /task-python-test

Ruby on Rails (plugin: ruby)
  implement a new feature              -> /task-rails-implement
  staff-level code review              -> /task-rails-review
  performance review                   -> /task-rails-review-perf
  security review                      -> /task-rails-review-security
  observability review                 -> /task-rails-review-observability
  reliability review                   -> /task-rails-review-reliability
  test strategy / scaffolds            -> /task-rails-test

Node.js / TypeScript / NestJS (plugin: node)
  implement a new feature              -> /task-node-implement
  staff-level code review              -> /task-node-review
  performance review                   -> /task-node-review-perf
  security review                      -> /task-node-review-security
  observability review                 -> /task-node-review-observability
  reliability review                   -> /task-node-review-reliability
  test strategy / scaffolds            -> /task-node-test

Go / Gin (plugin: go)
  implement a new feature              -> /task-go-implement
  staff-level code review              -> /task-go-review
  performance review                   -> /task-go-review-perf
  security review                      -> /task-go-review-security
  observability review                 -> /task-go-review-observability
  reliability review                   -> /task-go-review-reliability
  test strategy / scaffolds            -> /task-go-test

Rust / Axum (plugin: rust)
  implement a new feature              -> /task-rust-implement
  staff-level code review              -> /task-rust-review
  performance review                   -> /task-rust-review-perf
  security review                      -> /task-rust-review-security
  observability review                 -> /task-rust-review-observability
  reliability review                   -> /task-rust-review-reliability
  test strategy / scaffolds            -> /task-rust-test

React / Next.js (plugin: react)
  implement a new feature              -> /task-react-implement
  staff-level code review              -> /task-react-review
  performance review                   -> /task-react-review-perf
  security review                      -> /task-react-review-security
  observability review                 -> /task-react-review-observability
  reliability review                   -> /task-react-review-reliability
  test strategy / scaffolds            -> /task-react-test

Unity 2D (plugin: unity)
  implement a new feature              -> /task-unity-implement
  staff-level code review              -> /task-unity-review
  performance review                   -> /task-unity-review-perf
  security review                      -> /task-unity-review-security
  test strategy / scaffolds            -> /task-unity-test

Flutter / Dart (plugin: flutter)
  implement a new feature              -> /task-flutter-implement
  staff-level code review              -> /task-flutter-review
  performance review                   -> /task-flutter-review-perf
  security review                      -> /task-flutter-review-security
  test strategy / scaffolds            -> /task-flutter-test
```

> API contract and compatibility review runs inside the general review (`/task-code-review` and each stack umbrella), gated on changes to routes, controllers, DTOs, serializers, or a published spec. In `react`, Server Action and Route Handler input validation is covered by `/task-react-review-security`. Accessibility is handled during `/task-<stack>-implement` and checked at baseline depth inside the stack umbrella review. `unity` and `flutter` ship perf and security lenses only; their observability and reliability reviews fall back to the generic `/task-code-review-*` lens.

**Common decision points:**

- "Universal entry points vs stack-specific" - the `task-code-review*` skills (`review`, `review-perf`, `review-security`, `review-observability`, `review-reliability`) are **thin routers**: they auto-detect your stack and dispatch to `/task-<stack>-<verb>`. Use the universal entry point if unsure; for installed language plugins, calling the stack-specific skill directly skips the routing layer. `/task-onboard` is a **composing workflow**: it remains a direct entry point and weaves a stack-specific atomic into a single output. Feature implementation and test strategy have no universal entry point - invoke the stack workflow directly (`/task-<stack>-implement`, `/task-<stack>-test`).
- "Review code" vs "Review a design" - `/task-code-review` (and stack-specific reviews) target source code and PRs, and also handle pre-merge risk analysis of a change. Architecture workflows (`/task-design-architecture`, `/task-design-brief`, `/task-migrate-architecture`, `/task-dependency-upgrade`, `/task-breakdown-design`) each double as a review workflow for the corresponding artifact - paste an existing artifact instead of authoring requirements.
- "Full design" vs "Design brief" - `/task-design-architecture` produces the twelve-section record for an architecture board, compliance file, or cross-team contract. `/task-design-brief` runs the same analysis and emits a two-page, diagram-first document calibrated to the reviewer who has to approve it - change inventory, risk in user-visible terms, back-out, and the decisions being asked for. They are alternatives chosen by who consumes the artifact, not sequential steps; either feeds `/task-breakdown-design`.
- "Design brief" vs "Stakeholder brief" - `/task-design-brief` is for the reader who approves the design. `/task-design-stakeholder-brief` renders a design that already exists for the people it affects - client, product and project managers, partner teams, operators - who act on the change and approve nothing: what changes for each party and what each one does, with the internals left out and nothing unsafe to share. It designs nothing and has no review mode.
- "Requirements analysis" vs "Design" - `/task-analyze-requirements` checks a PO/PdM/PM requirements document against itself and the current system before anything is designed: ambiguity, conflicts, missing cases, and the questions to send back. It judges the ask; `/task-design-architecture` at `quick` judges a proposed mechanism. Its output feeds either design workflow.
- "Design-to-tasks breakdown" vs "Architecture" - `/task-breakdown-design` turns an approved design into a phased, dependency-ordered task graph with effort sizing (or, in review mode, critiques a breakdown someone else authored). Architecture produces the design proposal itself (boundaries, failure modes). Run architecture first, then break the resulting design into tasks.
- "Root cause" vs "Postmortem" - root cause runs during or immediately after an incident. Postmortem runs after resolution to extract systemic improvements.
- "PR conflict analysis" vs "Code review" - conflict analysis detects semantic conflicts across concurrent PRs (shared schema, API, shared code). Code review evaluates a single PR for quality. Run conflict analysis before batch-merging a sprint.
- "Upgrade plan" vs "Feature implement" - upgrade plan assesses the risk and effort of a version bump and produces a Go/No-Go recommendation. Feature implement writes the migration code. Run upgrade plan first.

## Plugin Catalog

| Plugin                               | Focus                                                                                                                                                                               |
| ------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [core](plugins/core)                 | Stack-agnostic workflows, governance, ops, and review patterns                                                                                                                     |
| [architecture](plugins/architecture) | Stack-agnostic architecture, re-architecture, delivery, and incident response: requirements analysis against the current system, unified system design (boundaries + entity model + API contracts + C4 diagrams), reviewer-calibrated design briefs for epic approval, stakeholder briefs for the people a change affects, monolith decomposition, service consolidation, legacy modernization, DB migration, dependency upgrade, design-to-tasks breakdown (HLD/LLD -> task graph), task-breakdown review, and the live incident lifecycle (alert triage, security signal triage, root cause). Every design and planning workflow doubles as a review workflow. |
| [java](plugins/java)                 | Java 21+ / Spring Boot 4.0+                                                                                                                                                         |
| [python](plugins/python)             | Python 3.11+, FastAPI (primary), Django (secondary)                                                                                                                                 |
| [ruby](plugins/ruby)                 | Ruby on Rails 8.1+                                                                                                                                                                  |
| [node](plugins/node)                 | Node.js/TypeScript, NestJS (primary), Express (secondary)                                                                                                                           |
| [go](plugins/go)                     | Go 1.25+ / Gin                                                                                                                                                                      |
| [rust](plugins/rust)                 | Rust 1.94+ / Axum / sqlx                                                                                                                                                            |
| [react](plugins/react)               | React 19 / Next.js 16 App Router / TypeScript fullstack. Server Components, Server Actions, Cache Components, Prisma data layer, self-hosted operations, TanStack Query, Zustand, Tailwind |
| [unity](plugins/unity)               | Unity 6.3 LTS 2D games (casual and puzzle). Engine-free rules core, URP 2D, UI Toolkit, Input System, Addressables; mobile primary, desktop secondary, WebGL tertiary |
| [flutter](plugins/flutter)           | Flutter / Dart 3 client apps. Riverpod, go_router, Dio, Drift, freezed; mobile primary, desktop secondary, web tertiary |

## Notes

- `core` is required by all other plugins.
- Each plugin folder has its own README with stack-specific usage and examples.

## License

This project is proprietary. All rights reserved.
