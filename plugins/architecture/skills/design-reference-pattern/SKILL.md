---
name: design-reference-pattern
description: Extract a design-doc house pattern from a company template or an approved prior design - section skeleton, depth, diagram and metadata conventions.
metadata:
  category: architecture
  tags: [design, template, house-style, documentation, approval]
user-invocable: false
---

# Design Reference Pattern

## When to Use

- A design workflow has a company template, an approved prior design, or both, and the deliverable must look like the ones the organization already approves.
- No reference exists - this skill still runs and returns the built-in fallback, so callers keep one code path.

## Rules

- **A reference supplies shape, not substance.** Never carry a fact, entity name, decision, number, or diagram element from a filled reference into the new document. Contamination is this skill's primary failure mode.
- **House structure wins on shape; required substance is never dropped.** Content the workflow requires that has no house section a reader would look in goes under an appendix heading when the deliverable carries an appendix, else into a clearly named section appended after the last skeleton section - with one line saying why it was added.
- **Never invent a house pattern.** No usable reference means the built-in template and `Source: built-in`; a reference that was supplied but rejected is still named under `Rejected`, so the caller can see it was considered. A pattern read from fewer than three headings, whose skeleton carries an `<unseen>` gap, or from a fragment classified as its nearest kind, is partial: `Confidence: Low` when no complete reference sits beside it, otherwise a cap on the aspects it contributes.
- **Read narrowly.** Only the supplied references and, at most, one instruction file's pointer section. Do not scan the project for more documents.

## Patterns

### Step 1 - Locate the reference

Precedence for the REFERENCE DOCUMENTS:

1. A path or pasted document in the request.
2. `Template:` and `Reference:` in a `## Design Docs` section (see below).
3. Nothing - built-in template.

A request-supplied reference wins its own kind, kind being what Step 2 classifies rather than the key name: a pasted blank template supersedes a pointed-at blank template, and the superseded one is named under `Rejected` and contributes nothing. It does not discard a reference of the other kind, so a pasted template and a pointed-at approved design are both used.

Read `## Design Docs` whenever one exists, even when a request-supplied reference already won - it carries metadata no reference document supplies. Look in `./CLAUDE.md`, `.claude/CLAUDE.md`, `./AGENTS.md`, or `./GEMINI.md` (first file carrying one), as key-value lines. `Template:` and `Reference:` are classified by Step 2, not by key name, so a `Template:` pointing at a filled doc is an approved design. `Approver:` fills `Reviewer`, `Tool:` fills the diagram tool, and any other key goes to `Other keys`. `Approver:` always wins, since a reference's sign-off names are never extracted - a template's own `Approver:` line is a slot, not a value. For `Tool:`, the references' tool wins where they show one (the most recent approved design's over a template's), and a different key value is recorded as a clash in `Divergence`; the key's value is used when the references show no tool or the built-in template is in use.

### Step 2 - Classify what was supplied

Extraction differs by kind. Classify before extracting.

| Kind | Signals | Extract | Never extract |
| --- | --- | --- | --- |
| Blank template | Placeholders, empty sections, author instructions, `<fill in>` | Section skeleton and order verbatim, metadata slots, any stated length or format rule (recorded under Depth convention), any stated diagram tool (recorded under Diagram convention) | - |
| Approved prior design | Real content about a real system, sign-off names, a version history | Skeleton, metadata slots, per-section depth, diagram tool and types actually used, tone, terminology | Every fact, entity, decision, number, and diagram element in it |
| Not a design doc | It is a PRD, ticket, runbook, or postmortem | Nothing | - |

For "not a design doc": name which artifact it looks like in `Rejected` and set it aside; fall back to the built-in template only when no valid reference remains. A fragment matching no kind's signals classifies as the nearest kind and caps the aspects it contributes. Status does not change the kind: a complete design still marked Draft is extracted as an approved design is, and its `Source` line adds `(draft)`. Whatever the kind, continue - do not stop the workflow.

Several references that survive Step 1: the most recent approved design wins on depth, tone, terminology, diagram tool and types (a template's stated tool counts only where no approved design shows one; Step 1 settles a clash with `Tool:`), a blank template wins on skeleton and metadata slots; with no template, the most recent approved design wins those too. Record any divergence in `Divergence`.

### The built-in template

Used when no valid reference remains. Skeleton: Context and Problem; Goals and Non-Goals; Current State; Proposed Design; Alternatives Considered; Risks and Rollback; Operational Impact; Open Questions. Metadata slots: author, status, reviewers. Depth: prose for Context and Proposed Design, bullets elsewhere. Diagrams: the `Tool:` value from `## Design Docs` when one is set, else Mermaid; one current state and one target. Tone: first-person plural. `Omits` lists whatever caller items find no home among the eight headings, since those resolve through Step 4 like any other.

### Step 3 - Extract the pattern

Pull only these:

- **Section skeleton** - headings verbatim, in order, including ones the workflow would not have produced. Where the reference is a fragment whose numbering implies sections you cannot see, record the gap in the skeleton as `<unseen>` at that position rather than renumbering.
- **Metadata slots** - the doc's identifying fields: doc ID, author, status, reviewer list, linked epic or ticket, and a version history. A metadata block rendered as a heading (`## Version History`) is a metadata slot, not a skeleton section.
- **Depth convention** - bullets or prose, roughly how much each section carries, and any length or format rule a template states.
- **Diagram convention** - the tool (Mermaid, PlantUML, draw.io export, screenshots), which diagram types appear, or that none do.
- **Terminology** - the house's naming conventions for systems, environments, teams, and roles ("squads", "PROD", a `-svc` suffix, capitalization style) - a term qualifies when a document about a different system would use it unchanged; the name of the system, component or team the reference is about never does, even when the new document is about the same platform.
- **Tone** - first-person plural, impersonal, or passive.
- **Omits** - content the house has no heading for, filled in Step 4 once the caller's list is known. A heading the approved designs leave empty is still a heading: an item is placed there, and the empty habit is noted under `Depth convention`, not `Omits`.

A house pattern that omits a section the workflow requires is a placement instruction, not a licence to skip the analysis.

### Step 4 - Map required content to house sections

The caller supplies its required-content list, and states whether its deliverable carries an appendix; absent that, it carries one exactly when the house skeleton has an appendix heading or a template's instructions name an appendix, however conditionally; when the skeleton has no appendix heading, the appendix headings sit after the last skeleton section, before a trailing metadata block such as a version history. Map every item to a house section before writing a word of the document. Place an item in a house section only when that heading would let a reader find it; a loose thematic fit misleads more than it helps. Items with no such section resolve as `appendix as <heading>` when the deliverable carries one, else `appended as <name>`. Nothing resolves as dropped.

Items with no house section that a single reader would look for in one place go in one appended section, or one appendix heading - a data migration plan and a rollback plan are both "how we get there and back"; a security sign-off is not. Unrelated items get their own. Name an appended section, or an appendix heading, for what it holds (appendix headings lettered A, B, ... in order of each heading's first required-content item, continuing after any letter the house appendix already uses; `<heading>` in the mapping row includes its letter), and never reuse a house heading that already exists elsewhere in the skeleton. Appended sections sit after the last skeleton section and before a trailing metadata block such as a version history, continuing the skeleton's numbering where it has one, in order of each section's first required-content item (`<name>` in the mapping row includes its number). Each appended section carries its reason in the mapping row. Every item resolving as appended or appendix is listed under `Omits`.

## Output Format

Internal contract. The calling workflow applies it and never emits this block; this skill's output is this block and the mapping table, and the document itself is the caller's. Four things always reach the document: the skeleton with its metadata slots (an `<unseen>` gap is a marker in this block, never a heading in the document), the `Reviewer` value when an `Approver:` was supplied (in the reviewers slot, or as a metadata line at the top when the pattern has none), the `Attribution` line, and one line under each appended section or appendix heading saying why it was added - the mapping table's `Reason` is where that line is drafted. `Other keys` are reported verbatim for the caller to act on and reach the document only where the caller maps them.

```
House pattern:
  Source: {one line per reference used - "template: <path or pasted>" | "approved design: <path or pasted>{ (draft)}" | the single line "built-in"}
  Rejected: {one line per supplied reference not used - <path or paste> followed by the artifact it looks like, "superseded by <which>", or "could not be read" | "none"}
  Confidence: {High | Medium | Low}{ - capped on <aspects> by a partial reference}
  Section skeleton: {ordered house headings verbatim, appended ones excluded, with "<unseen>" where a fragment's numbering implies a section you cannot see | built-in (see The built-in template)}
  Metadata slots: {slot names the pattern carries, e.g. doc ID, author, status, reviewers | none}
  Reviewer: {the Approver value, whether or not the pattern has a slot for it | none supplied}
  Depth convention: {per-section note, including headings the house leaves empty and any stated length or format rule | not observable - headings only | built-in}
  Diagram convention: {tool and types | tool only, no diagrams observed | types only{; tool from Design Docs: <tool>} | none observed | none observed; tool from Design Docs: <tool> | built-in: <tool>, one current state and one target}
  Terminology: {house terms | none observed}
  Tone: {first-person plural | impersonal | passive | none observed}
  Omits: {content the house pattern has no heading for | none}
  Appendix: {carried | not carried} - {stated by the caller | <the house appendix heading or template instruction that decides it> | no appendix heading or instruction in the pattern}
  Divergence: {one line per disagreement between references or against a Design Docs key | none}
  Other keys: {unrecognized Design Docs keys, verbatim | none}
  Attribution: {one sentence naming every reference followed, or "built-in template"}
```

```
Content mapping:
| Required content | House section | Placement | Reason |
| --- | --- | --- | --- |
| <caller's item> | <house heading, or "-" when not placed> | {placed \| appended as <name> \| appendix as <heading>} | {"-" when placed \| why otherwise} |
```

Contract: every required-content item the caller supplied appears as a row, and `Attribution` is assembled from `Source` once Step 4 completes. Metadata slots names the slots, never their values.

`Confidence` is decided on the best evidence available, then capped:

- `High` - a complete blank template plus at least one complete approved design.
- `Medium` - one complete reference of either kind, or several complete references of the same kind.
- `Low` - every reference is partial (a skeleton inferred from fewer than three headings or carrying an `<unseen>` gap, or a fragment classified as its nearest kind, with no complete reference beside it), or the built-in fallback was used.

## Avoid

- Adding sections the house pattern does not have "for completeness" - map them or append them with a stated reason
- Reproducing a reference's defects (a missing rollback section, an unowned risk) as if they were house style
