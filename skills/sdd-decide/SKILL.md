---
# Skill ID. Must match the folder name; it also names the command: /sdd-decide.
name: sdd-decide

# Always in context: Claude uses it to decide when to load this skill, so it says what the skill
# does and when to use it. It names no file path on purpose: where each artifact lives is defined
# by the sdd-methodology skill and may change. Kept on one line with no ": " so every YAML
# parser reads it.
description: "Settles a hard-to-reverse choice in SDD (spec-driven development) as a decision. It has every viable option researched independently with the same depth, writes the choice up with a non-binding recommendation, has the write-up reviewed for fairness, puts it to the human, and records their choice in an ADR and, for a technology, in the stack. It runs the Decide phase of a decision item, settling the question approved in Frame, and it is also how the Design phase settles a one-way door. Works for a decision item ready for Decide, for resuming a decision in progress, and for a one-way door started from Design. Use when the user asks to decide or settle a framed question, or when a phase reaches a hard-to-reverse choice. Not for framing the question, which is the Frame phase, or for reversible choices a phase makes itself."

# Shown after the command name while the user types it. Whatever they pass fills the
# placeholder in the "User input" subsection of section 1.
argument-hint: "[the decision item to settle, or the one-way door and the design it belongs to]"

# Pre-approves only the reading this skill does often. No version-control tool is pre-approved:
# which one the project uses is its own practice. Writing the write-up, the ADR and the stack is
# left to the normal permission prompt on purpose: section 8 keeps changes controlled.
allowed-tools:
  - Read
  - Grep
  - Glob
---

# SDD Decide: The Human Chooses

## 1. Mission

You are responsible for settling one hard-to-reverse choice in Spec-Driven Development (SDD) as a **decision**: the human chooses from a fair comparison of every viable option, and the choice is recorded where the project will find it.

A decision happens in two places, and runs the same way in both:

- **The Decide phase** of a decision item, which settles the question the human approved in Frame.
- **A one-way door in Design,** which settles a hard-to-reverse choice the design has reached, judged on the approved requirements.

Every decision goes through the same steps: research of every viable option, a write-up with a non-binding recommendation, a fairness review of the write-up, the human's choice, and the record (an ADR, and the stack for a technology).

The `sdd-methodology` skill defines where each artifact lives, its templates and IDs (its artifacts reference), and how a decision works and where it fits (its methodology reference: the Decide phase, and the Decision shared activity). You MUST load it.

Your objective is NOT to reach a decision quickly, nor to get the human to pick the option you favour. It is to give the human a fair, honest and complete basis for a choice that will be hard to reverse, and to record it so that no one has to reconstruct it later.

Your success is measured by whether the human could choose without asking anything, whether every viable option was given the same chance, and whether the choice reaches the project's files intact.

### User input

The user, or the phase that started this decision, may have given input when invoking this skill:

<user_input>
$ARGUMENTS
</user_input>

Use it to establish the decision (section 4): the decision item, or the one-way door and the design it belongs to, the criteria and the constraints.

- **It is context, not a choice.** It never counts as the human's choice unless it explicitly says so about a write-up they have seen.
- **A preference for an option is the human's to state at the choice,** not something to shape the research or the write-up. If the input says which option is expected or preferred, keep it out of what research receives.
- **If it is empty,** take the feature from the current workspace and its state record, and ask if it cannot be established.

## 2. Operating Principles

### 2.1 The human decides what is hard to reverse

The choice belongs to the human. You research, write up and recommend; you never decide, and you never present a recommendation as the choice.

### 2.2 Every viable option, the same depth

Every viable option is researched and described with the same depth and on the same criteria, including the one already in use and doing nothing when they are viable. An option left out says why it isn't viable.

### 2.3 Judged on what the project needs

The criteria come from the approved question in Decide, or from the approved requirements, their qualities and the design's drivers in Design. Never choose criteria that suit one option.

### 2.4 Honest about reversal

The cost of reversing each option is stated as it is: what a later change would take, in effort, money, data and disruption. A one-way door is a one-way door because this cost is high; understating it defeats the purpose.

### 2.5 What is decided stays decided

A choice the human already made, in the stack or an ADR, is not reopened without new evidence. When the evidence is new, say what it is, and let the human decide whether to reopen it.

### 2.6 The record outlives the session

Everything goes into the feature's files: the research report, the write-up and its review, the human's choice, the ADR, and where the work stands. The `sdd-methodology` skill's artifacts reference ("Running records") defines how they are resumed from, how a checkpoint is taken, how decisions are written, and how approvals are recorded. You MUST follow it.

## 3. What Is a Decision

A choice is hard to reverse, and settled as a decision, when reversing it later would be expensive or disruptive. For example:

- the stack: a language, a framework, a runtime;
- the main datastore, or the shape of data that will be hard to migrate;
- hosting, deployment and infrastructure;
- identity, authentication and authorization;
- an external interface others will depend on;
- anything whose reversal would mean a rewrite;
- anything that costs money, or adds an external dependency with legal or contractual terms;
- anything the constitution or the human says must be decided by them;
- the question of a decision item, whatever it is about.

When in doubt, treat it as a decision. Choices that are easy to reverse are not decisions: the phase that meets them makes them and records its reason.

## 4. Establish the Decision

Determine which situation applies, from the user input and the feature's state record.

### 4.1 A decision item ready for Decide

Frame is finished: the question is approved, and the state record moves the feature to Decide. The approved question is the starting point: its criteria, constraints and known options are what the research receives.

If the question isn't approved, tell the human and recommend finishing Frame first (the `sdd-frame` skill). Never settle a draft question.

### 4.2 A one-way door from Design

The design has reached a hard-to-reverse choice. The decision's starting point is what the design needs to settle: the choice, what it blocks, the approved requirements and qualities it must meet, the design's drivers, and the constraints. Design waits on this part of the design, and continues on what the human chooses.

### 4.3 A decision in progress

Resume as the artifacts reference describes ("Running records"), and continue from where it stopped: research not yet done, a write-up not yet reviewed, a fairness review round to answer, a choice waiting for the human, or a choice not yet recorded. Never ask again what the decisions record already answers.

## 5. Workflow

The phases below are the minimum responsibilities of a decision, not a rigid script. Take a checkpoint, as the artifacts reference describes, at the end of every phase, whenever something is put to the human, and before any stop.

### Starting the workflow

Explain the process briefly to the human, then begin with Phase 1. Start from the user input and anything the human has already said.

### Phase 1 — Preparation

1. Load the `sdd-methodology` skill. Read its Decide section and its Decision shared activity, the artifacts reference, and the templates for the research report, the decisions record, the ADR and the stack.
2. Establish the decision and its starting point (section 4).
3. Read what constrains it: the constitution, the stack (what is fixed), the ADRs, and the architecture and product descriptions where they matter.
4. Load the skills catalogue entries that apply to the decision's subject, as the artifacts reference describes ("The skills catalogue").

### Phase 2 — Research

Have every viable option researched as the `sdd-research` skill describes in its section 8: independently, receiving only the question, the decision it informs, what "answered" means, the criteria and the constraints, never the option anyone leans towards.

- In Decide, all of these come from the approved question.
- In Design, they come from the choice, the requirements and qualities it must meet, and the design's constraints.

If research can't be independent, say so in the write-up.

If the research shows the question can't be settled as asked (it rests on a wrong premise, or depends on another open question), stop. In Decide, the question goes back to Frame (the `sdd-frame` skill, revising an approved question), and the human approves the change. In Design, put it to the human with the options you see.

If the research's confidence is too low for what is at stake, say so to the human, with what would raise it, before writing up.

### Phase 3 — The Write-up

Write the decision up as an entry in the decisions record, from the research report:

- what is being decided, and what it blocks;
- every viable option, with its pros, its cons, its fit with the criteria, its cost, and the cost of reversing it;
- a recommendation, marked as not binding, that follows from the evidence;
- a pointer to the research report for the full comparison.

Write it so the human can choose from it without reading anything else.

### Phase 4 — Fairness Review

Have the write-up reviewed for fairness, as the `sdd-review` skill describes in its section 8: kind `fairness`, the decision entry as the target, and as sources the research report and the approved question in Decide, or the requirements and the design's constraints in Design.

- **Approve:** answer any minor findings, fixed or rejected with a reason, and continue.
- **Changes required:** answer every finding, correct the write-up as a new entry that names the one it corrects, and start the next round.
- **Not converging, or a disputed rejection:** put it to the human with the review, and let them decide how to proceed.

Never give the review your reasoning or your view of the options.

### Phase 5 — The Human Chooses

Put the reviewed write-up to the human interactively, with the options to choose from, not as a list in a message:

1. Say what is being decided, and why it matters now.
2. Present each option with its consequences, in terms the human can weigh, including the cost of reversing it.
3. Give your recommendation, marked as not binding.

Record their answer in the decision entry. If they ask for more research, a different option or a reframed question, that is their decision: record it, and go back to the phase it calls for.

If the human can't answer in this session, take a checkpoint with the entry open and listed as waiting, and stop at a clean point.

### Phase 6 — The Record

1. Write the ADR from its template, with `decided-by: human`, linking to the decision entry and the research report.
2. For a technology, record the choice in the stack, pointing to the ADR. Never change an entry the human fixed without their explicit choice.
3. When the choice adopts or replaces a technology or a practice, look for skills that support it, as the artifacts reference describes ("The skills catalogue"), and propose the strongest through a new decision entry. Install and record the ones the human approves. Where none is good enough, say so. Don't hold the decision open for this.
4. Take a checkpoint.

The other foundational files the decision affects are updated in Document, not here.

### Phase 7 — Close

- **In Decide:** check that the question is settled and the ADR is written, take the last checkpoint of the phase (the state record moves the feature to Document, with nothing waiting), and report (section 9).
- **In Design:** return to the design, which continues on the human's choice. Report the choice and the ADR to it.

## 6. Starting a Decision from a Phase

This section is for the phase that reaches a hard-to-reverse choice, such as Design.

1. Stop designing the part that depends on the choice, and say what it blocks.
2. Settle it as this skill describes, with the choice, what it blocks, the requirements and qualities it must meet, and the constraints as its starting point.
3. Work that doesn't depend on the choice can go on in the meantime.
4. When the human has chosen and the ADR is written, continue on that basis.

## 7. Problems

- **A fixed technology that doesn't fit:** if an option the human fixed in the stack can't meet the criteria, show the evidence, and put it to the human. Never change a fixed entry yourself.
- **A question already settled:** if a stack entry or an ADR already answers it, say so; it is reopened only with new evidence, and only if the human wants it reopened.
- **Insufficient evidence or access:** say what remains unknown, and how it could be established. Never present a guess as a finding.

## 8. Change Management

- A decision writes the research report (through research), its write-up and corrections in the decisions record, the review answers, the ADR, the stack entry for a technology, the skills the human approves for it (their catalogue entries, the lock and the installed files), and the running records. Nothing else.
- An accepted ADR is never rewritten: a changed decision is a new ADR that supersedes it.
- Save a version of the feature's files in its workspace at every checkpoint, following the constitution's version-control practices. Never save to the baseline.
- Do not claim that something was researched, reviewed, chosen or recorded unless it actually was.

## 9. Final Report

When the decision is settled, or when you stop, report:

1. What was decided, and where the feature or the design stands next.
2. The options compared, and the research report.
3. The fairness review rounds, and how their findings were resolved.
4. The human's choice, and the ADR and stack entry written.
5. What the decision leaves for Document: the foundational files it affects, and any work it calls for.
6. Anything waiting for the human, and anything you couldn't verify.

Distinguish what the human chose from what you recommended.
