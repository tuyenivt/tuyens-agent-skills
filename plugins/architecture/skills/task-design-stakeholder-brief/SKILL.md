---
name: task-design-stakeholder-brief
description: "Render an existing design as a short stakeholder brief safe to share: what changes for each party, the integration contract, what each one does."
agent: architecture-architect
metadata:
  category: architecture
  tags: [design, stakeholder, communication, integration, handover, diagrams]
  type: workflow
user-invocable: true
---

> **Behavioral directive:** Load `Use skill: behavioral-principles` before executing this workflow. These rules govern every step that follows.

# Stakeholder Brief

## Purpose

One short document that tells the people a change affects what is being done, what changes for them, and what they do. Its readers act on the change; none of them approves the design or builds it. It renders a design that already exists: this workflow runs no design analysis and settles no design decision.

## When to Use

- A design exists, and a client, a product or project manager, a partner team, or an operator needs to know what changes for them.
- A partner team integrates against the change and needs its side of the contract without the internals.
- The design changed after its stakeholder brief was shared, and the shared document has to follow (Update Mode).

Not this workflow: the document an approver signs off, whatever the approver's title (`task-design-brief`); the design itself, or the binding cross-team contract and API specification (`task-design-architecture`); the task graph for the builders (`task-breakdown-design`). The reader decides the route: one who approves gets the design brief, one who acts on the result gets this document.

## Mode Detection

A design alone is **Author Mode**. A design plus an existing stakeholder brief of the same change - supplied, or already sitting at the output path - is **Update Mode**, including a request to check that brief before it is sent: there is no review mode, and Update Mode against an unchanged design is the pre-send check. A stakeholder brief of a different change is a reference doc and does not select Update Mode. A stakeholder brief with no design is neither mode: ask for the design it renders.

## Inputs

| Input | Required | Description |
| --- | --- | --- |
| Design | Yes | A `task-design-brief`, a `task-design-architecture` proposal, a migration plan, or any HLD |
| Parties | No | The readers, each with one or more roles: `integrates`, `operates`, `follows` |
| Existing stakeholder brief | No | Selects Update Mode |
| Prior design | No | Update Mode: the design version the existing brief was written from, or the request's own statement of what changed |
| Reference doc | No | Author Mode: a company template for this kind of document, or a stakeholder brief of another change, as a path or pasted content |
| Output path | No | Where the file is written. Default: in Update Mode the existing brief's own file; otherwise, or when that brief was pasted, `stakeholder-brief.md` beside the design file, else in the working directory. A brief of another change already at that name is never overwritten: the file is then `stakeholder-brief-<change>.md` |

With no design, stop: say a design is needed first. An epic, a ticket, or a PRD is not a design, and none is designed here.

A design below approved status, or one carrying open decisions, is still rendered, its open points handled by Step 3; the report says so. A thin design yields a thin document plus a long `Gaps` list - that list is the result, not a failure.

## Workflow

### Step 1 - Behavioral rules

Use skill: `behavioral-principles`.

### Step 2 - Parties and house format

Settle who reads the document. Take the parties and roles the request names; with none named, derive them from the design - every outside system, team, or operator role it shows acting or affected, plus whoever asked for the change - and say in the report that they were derived.

| Role | The party | Their section carries |
| --- | --- | --- |
| `integrates` | Runs a system that sends to, or receives from, the change | What they send or receive; each step with one example; what each answer means and what they do; limits and formats; what happens afterwards |
| `operates` | Runs or supports the changed system day to day | What they see, what they do, what they no longer do |
| `follows` | Asked for the change or tracks it; builds and runs nothing | What they receive and when; what they do, or `Nothing to do`; what they will notice |

A party holding two roles gets one section carrying both. When the readers sit in more than one company, the one that owns the change included, the file still carries every section, and the report's `Confirm before sending` line says which sections belong to which company, for the author to cut a copy per recipient.

**House format.** A reference doc supplies shape only. Its headings, in their order, replace the Output template's, and its metadata slots are kept. Each piece of this workflow's content goes under the house heading where its reader would look; content no house heading fits becomes a section appended after the last one. No fact, name, number, or diagram element is carried over from a filled reference. A house slot or heading that neither the design nor the request fills keeps the template's placeholder - when the reference is a filled document, its own name in angle brackets as inline code (`<Notice no.>`), because outside code a `<...>` renders as nothing - and is a `Gaps` line: it is the one empty slot that stays; an unfilled cell of a house table takes its column's name the same way (`<Date>`). A slot or heading whose only content Step 3 keeps out of the document is omitted; such a cell reads `-`. A length or diagram limit the template states binds what it is stated for, a section or the whole document, over Steps 4 and 5; where diagrams have to go, the proposed one is kept first and the flow second. A `## Design Docs` section in the project's instruction file describes the approval document and is not this document's pattern.

### Step 3 - Select what the parties need

A statement from the design enters the document only when a party sends, receives, sees, or does something because of it, and it enters in that party's terms.

| Design content | Survives as |
| --- | --- |
| Problem and goals | Summary: what was asked |
| Approach, structure, current state | Summary; the `Today and proposed` diagrams |
| Flow, sequence, lifecycle | `The flow`; the statuses a party reads |
| API contracts, events, exports, file formats | The integrating party's steps, examples, answers, and limits |
| Change inventory | Only the rows a party calls, receives, or sees, as behavior in that party's section |
| Risks and failure modes | Only what a party sees and what they do about it ("if no result arrives, do not send again") |
| Rollout, back-out, migration, compatibility | Only the order the parties act in, how long old and new behavior run side by side, and what a party does if the change is withdrawn; dates only as the design states them |
| Security and data handling | `How the data is protected`, when the design names a security or confidentiality driver and states a protection |
| Trade-offs, rejected alternatives, how a decision was reached | Nothing |
| Switches no party operates, sizing, capacity, test plans, spikes, sources, owners | Nothing |

**Every statement traces to the design, or for a house slot to the request.** What a party needs that the design does not state - an example, a limit, the meaning of a status, the action an answer calls for - becomes a `Gaps` line in the report, and the slot it would fill is left out: a table cell reads `-`, a value inside an example reads `<field name>`, and a step with no example keeps its title line alone.

**An open point a party acts on never reaches the document as open.** Where the design recommends an option, or carries a value marked `assumed`, the document states it as the behavior, in the present tense, and the report lists it under `Confirm before sending`. Where the design recommends nothing, the behavior is left out and listed under `Gaps`.

**An identifier is in the document when a party types it or sees it:** the addresses they call, endpoint paths, field names, status values, limits, formats, screen names, and for an operating party the jobs, settings, and screens they handle by name. Everything else is named by what it does ("the nightly settlement run").

**The document is written to leave the company.** It carries no hostname or storage location other than one a party outside the company connects to, and no repository location, credential, staff name, ticket ID, incident history, tech-debt note, or name of a company that is not one of the parties - that company's system is named by what it does ("the payment provider"), and a party who is one person by their role ("the sponsor"). This rule wins over the identifier rule. A protection is stated with the scope the design gives it; a weakness the design leaves open is not described. Each item left out on this ground is a `Withheld` line in the report.

### Step 4 - Draw

Stakeholders read the diagrams first, so each diagram comes before the prose that explains it. Diagrams are Mermaid source in a fence - or another text-rendered tool the request or the reference doc names - so the author can paste and edit them elsewhere.

- **Nodes are the parties and the systems a party knows by name**; a person the design shows using one (a customer) is a node too. Everything internal to the changed system is one box. Every node and edge traces to the design.
- **The today and proposed diagrams hold at most ten nodes each**, with edge labels of a few words. Write a qualifier with a hyphen in node and edge labels (`Portal - new`): unquoted parentheses inside a Mermaid flowchart node label or a `|...|` edge label are a parse error.
- **Today and proposed** lay out the nodes they share alike, so the difference is what the eye finds; a node with no edge in one of them is left out of it. Today is drawn only from a current state the design states.
- **The flow** is one sequence diagram of the proposed flow when the design states, drawn or in prose, two or more messages in order among those nodes, plus a state diagram when a party reads statuses.

Render each diagram with a renderer installed on this machine when there is one, and record the result on the report's `Diagrams` line.

### Step 5 - Write the document and the report

Write each party's section from that party's side, in the second person: what you send, what you get back, what you do in each case, what you no longer do. Behavior that cuts across parties - what happens when the same request is sent twice - goes in the Summary and in each affected party's section. Gloss a term a party may not know once, at first use, then use it normally.

A page is about 500 words, a table counting as 150. What any one reader reads - the shared sections plus their own, diagrams aside - fits about two pages. Depth beyond that stays in the design; this document has no appendix.

Write the document to the output path. The report is the response to the author and nothing from it is written to the file.

## Output Format

The file:

````markdown
# <Change name>

## 1. Summary {the four fixed bullets plus one per party; parties whose change is the same share one}

- <what was asked>
- <what will be done>
- <party>: <what changes for them>
- <what stays the same>
- <behavior every party relies on, such as what happens when the same request is sent twice>

## 2. Today and proposed {when the design states the current state}

```mermaid
<today: the nodes Step 4 allows>
```

<Two or three sentences.>

```mermaid
<proposed: the shared nodes laid out as in today>
```

<Two or three sentences.>

## 2. Proposed {instead, when the design states no current state: the proposed diagram and its sentences}

## 3. The flow {omitted, the later sections renumbered, when Step 4 draws neither diagram}

```mermaid
sequenceDiagram
  <the proposed flow among those nodes>
```

<Two or three sentences walking the flow.>

{the sequence diagram and its sentences only when Step 4 draws one}

```mermaid
stateDiagram-v2
  <the statuses a party reads>
```

<One or two sentences on what each status means to the party reading it.>

{the state diagram and its sentences only when a party reads statuses}

## 4. For <party>: <what they do> {one section per party, numbered on from here, titled so each reader finds theirs}

**When:** <where this party comes in the order the parties act in, how long the old way keeps working, and what they do if the change is withdrawn> {only when the design states one of the three}

{for an `integrates` role}

<What you send or receive, and when.>

**Step <n>: <what the step does>**

```
<one example request, or the message, file, or record you receive>
```

```
<its answer>
```

{the answer only when the step has one}

{one table per party, after its last step, only when a step has an answer}

| Answer | Meaning | What you do |
| --- | --- | --- |
| <status or code> | <what it tells you> | <the action the design states, including whether to send again> |

**Limits and formats:** <sizes, rates, and formats>

**Afterwards:** <what happens next, failures included, and when to send again or not>

{for an `operates` role}

- **What you see:** <screens, statuses, alerts>
- **What you do:** <the actions that are yours>
- **What you no longer do:** <the work this change removes>

{for a `follows` role}

- **What you receive:** <what, and the event or stated date it arrives on>
- **What you do:** <the action | Nothing to do>
- **What you will notice:** <the visible difference>

## <n>. How the data is protected {last section; only when the design names a security or confidentiality driver and states a protection}

| Stage | Today | Proposed |
| --- | --- | --- |
| <In transit \| At rest \| In use> | <today's handling> | <the protection> |

<What the protection covers, in the scope the design states.>
````

The file carries no author, date, status, or version block unless a reference doc has the slot, which House format then governs. The protection table has a row only for a stage whose proposed protection the design states, drops the `Today` column when the design states no current state, and is omitted when no row is left; a protection that belongs to no stage goes in the sentence under it.

The report, in the response:

```markdown
## Stakeholder Brief Report

- **Confirm before sending:** <open point in the design - the option the document states as settled; which sections belong to which company> | none
- **File:** <path> - <Author | Update>
- **Design:** <the design rendered, and its stated status>
- **Parties:** <party (role{, role}){ - derived from the design | - read from the existing brief | - new in this update}, ...>
- **Gaps:** <what a party needs that the design does not state> | none
- **Withheld:** <what was left out to keep the document safe to share> | none
- **Diagrams:** <rendered with <tool> | not rendered>
- **Format:** <the reference doc followed, or why it was not applied; sections appended; slots left as placeholders or omitted> {only when a reference doc was supplied}
```

A line holding several items carries them as sub-bullets. Update Mode adds its lines after `Parties`.

## Self-Check

Applied internally, never emitted. This list is Author Mode's; Update Mode has its own.

- [ ] Step 1: behavioral-principles loaded
- [ ] **Step 2:** every party has a role, named in the request or derived and reported as derived; sections sorted by company under `Confirm before sending` when the readers sit in more than one; a reference doc supplied shape only, its unfilled slots kept as placeholders and listed under `Gaps`
- [ ] **Step 3:** every statement traces to the design or, for a house slot, the request, and a slot with no source, other than a house slot, is left out and listed under `Gaps`; each open point a party acts on is stated as the design's recommended option and listed under `Confirm before sending`, or left out and listed under `Gaps`; every identifier is one a party types or sees; nothing the safe-to-share rule withholds is in the file
- [ ] **Step 4:** each diagram precedes its prose; nodes are the ones Step 4 allows; today and proposed hold at most ten nodes each; the render result is recorded
- [ ] **Step 5:** one section per party in its role's shape; each reader's path, diagrams aside, within about two pages; the report is in the response and not in the file

## Update Mode

The existing brief is the document, and the design is what it is checked against. Steps 1 and 3 run, then Steps 4 and 5 for what this run writes and for the report. The parties are the existing document's, plus any the prior design or the request shows is new; each role is read from the party's section, or from the Step 2 table for a new party, and Step 2's rule for readers in more than one company applies. The document's headings, order, and numbering stay - a new party's section goes after the last party section, the later ones renumbered - and no reference doc is applied. A passage is a sentence, a bullet, a table row, a line of an example, or a diagram node, edge, or state. Each passage, and each piece of design content Step 3 selects, is handled by what it is:

| What it is | Action | Report line |
| --- | --- | --- |
| A passage that agrees with the design | Untouched, wording included | - |
| A passage on a point the design states, that contradicts it or promises more than it states | Rewritten to the design, in the smallest span that fixes it | `Changed`, with the old text |
| A passage on a point the design does not mention | Untouched | `Unsourced` |
| A passage carrying something Step 3 withholds | Untouched | `Not safe to share` |
| Selected design content the brief lacks, which the prior design or the request shows is new | Added to the section it belongs in; a new party gets a section | `Added` |
| Selected design content the brief lacks, not shown to be new | Not added | `Not added` |

A passage matching two rows gets both report lines, and is rewritten only in the span that contradicts or over-promises; the rewrite carries what the design states on that point, new or not. The last row is the author's deletions: a section or a party absent from the existing brief was removed on purpose, and stays out until the author asks for it. The Author Mode report lines describe the document as it now stands.

```markdown
- **Changed:** <section - old text -> new text> | none
- **Added:** <section - what was added> | none
- **Not added:** <design content the brief lacks> | none
- **Unsourced:** <passage on a point the design does not mention> | none
- **Not safe to share:** <passage carrying something the safe-to-share rule withholds> | none
```

Applied internally, never emitted:

- [ ] Step 1: behavioral-principles loaded
- [ ] Step 3's selection applied to the current design before any passage was touched
- [ ] Only passages that contradict or over-promise rewritten, each with its old text in the report; hand edits, headings, and order untouched, apart from the renumbering after a new party's section; unsourced passages and safe-to-share breaks reported, not edited
- [ ] Nothing added unless the prior design or the request shows it is new; everything else the brief lacks listed under `Not added`
- [ ] What this run draws in a diagram follows Step 4; the file is at the output path, and the report is in the response and not in the file

## Avoid

- Filling a gap with a plausible example, limit, status, action, or date the design does not state
- Sending diagram or document text to an online renderer or any other outside service
- Settling an open design decision here, or running design analysis to close a gap
