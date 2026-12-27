# The SDD methodology in detail

This document explains how a project is onboarded to SDD, and then how each piece of work travels through it, from the request to the human's acceptance: the phases, what each one aims for, what it starts from, what happens in it, what it produces, and when it is finished.

Where each file lives, what it holds and how it is versioned is described in [artifacts.md](artifacts.md); the templates are in this skill's `templates/` folder.

## 1. Core concepts

### The specification is the contract

Every feature starts as a written specification: a **brief** (the problem, the users, what success looks like, the scope) and **requirements** (what the feature must do, as observable behaviour, each with acceptance criteria). Once approved, they are the contract. The design, the plan, the code, the tests, the reviews and the documentation are all checked against them.

A decision builds nothing, so it is not specified this way: it starts from the **question** it must settle, which the human approves in Frame (section 11). Once approved, the question is its contract.

### The human decides what matters

The human decides:

- The intent: the answers to the questions, and the approvals the spec requires.
- Hard-to-reverse choices (**one-way doors**).
- The order of the roadmap: what is built next, what waits, and what is dropped.
- Scope, risk, cost and legal matters.
- Anything that can't be resolved from the files and the evidence.

Everything else is decided as the work goes, inside the approved scope: how an artifact is structured, implementation details, a library within the chosen stack.

### Assumptions

When information is missing and the decision isn't the human's, the work doesn't stop. A sensible default is chosen and written down in the artifact as an assumption (`ASM-nn`), with its reason. The human sees the assumptions at the next approval and can overturn them.

### Files are the record

Everything of substance lives in files: the artifacts, the reviews, the questions and decisions, and where the feature stands. Nothing depends on a conversation being remembered, so the work can stop at any point and resume from the files.

Each feature keeps two running records next to its artifacts: its **state** and its **decisions**. They are updated at every checkpoint, and saved as a version in the feature's workspace. How they are kept is described in [artifacts.md](artifacts.md) (section 7).

### Traceability

Every item has an ID, and links point upward, from what was built to what it was built for:

```
requirement ◄── acceptance criterion ◄── task ◄── test, saved version
     ▲
     └── component / interface
```

So at any point you can ask: is every requirement designed for, is every acceptance criterion delivered by a task, does every acceptance criterion have a test that passes? The IDs and how they link are defined in [artifacts.md](artifacts.md).

### Versions and staleness

The brief, the requirements, the design and the plan each carry a version and list the versions of the artifacts they were built from. When an artifact changes after it was reviewed or approved, its version goes up, and every artifact built on the older version becomes **stale**: it must be checked again, and either confirmed or revised in turn.

## 2. Onboard: before the first feature

**Aim.** To establish, with the human, the project-wide context every feature builds on, so that no feature has to invent it. Onboarding runs once per project, before its first feature. The `sdd-onboarding` skill covers how it is done.

**Starts from** whatever already exists: the human's description of the project, any documents, diagrams or standards they have, and, in an existing project, the repository itself. A project may be:

- **Greenfield:** no meaningful implementation exists yet, though decisions, requirements or standards may.
- **Brownfield:** an existing system must be understood first.
- **Mixed:** for example a new service in an existing repository, with a chosen stack but no code.

### The foundational files

Onboarding produces the **foundational files**, each from its template:

- **The constitution:** the project's engineering principles, its non-negotiable constraints, and the practices everyone must follow.
- **The stack:** the technologies the project uses, and which of them the human has fixed.
- **The product description:** what the product is, why it exists, whom it serves, what it can do, its domain language and its business rules.
- **The architecture description:** how the system is structured, how its parts work together, and its known debt.
- **The skills catalogue:** the skills the project relies on as reference for its technologies, patterns, principles and practices, and the phases in which each applies.
- **The documentation catalogue:** every other document the project must keep current, such as those the company, a regulation or the team requires, and what makes each one need an update.
- **The roadmap:** the small increments the product will grow by, in order (section 3).

Each file holds one kind of knowledge, and the same fact is never kept in two of them. The exact set of files is described in [artifacts.md](artifacts.md), and each has its template.

### The readiness verdict

Onboarding ends with one of three verdicts, based on what the files actually contain, not on whether they exist:

- **READY:** the files are coherent and complete enough to begin SDD. What remains open is documented and doesn't block.
- **READY WITH CAVEATS:** SDD can begin, but named limitations or open decisions need attention in the phases they affect.
- **NOT READY:** a material gap, contradiction or unresolved constraint prevents a reliable start. What must be resolved is stated.

Not every decision has to be made at onboarding. Requirements, detailed architecture and implementation choices belong to the features, unless the project can't start safely without them.

### Keeping them current

Onboarding happens once, but the foundational files live as long as the project. Features read them and use them as the project context. For example:

- Define starts from the next ready roadmap item, and reads the product description and the constitution.
- Design adds to the stack and the architecture decisions.
- Build follows the constitution's practices and the stack.
- Every phase loads the skills the catalogue lists for it and for the work at hand, and proposes new ones when they would help.
- Document brings the product and architecture descriptions, and every document in the documentation catalogue that the feature affects, in line with what was built, and closes the feature's roadmap item.

The foundational files can also be reviewed or updated deliberately at any time, outside any feature, with the same care as when they were first written.

## 3. The roadmap: what to build next

**Aim.** To keep the product growing in small, independently deliverable steps, so that the next feature is always one that can be carried out and handed over on its own, and nothing a feature leaves for later is lost.

The roadmap is a foundational file. It holds the items still to come, in the order the human has chosen, and those already delivered, split or dropped. Each item is a future feature: one item, one feature. The `sdd-roadmap` skill covers how it is kept.

### Kinds of item

Every item has a **kind**, which decides the path its feature takes through the phases (section 4, "Paths by kind"):

| Kind | What it delivers | For example |
|---|---|---|
| **Change** | something built: behaviour that users or callers observe, or a change to how the product is built, run or worked on that its developers or operators observe | a learner signs in; a user opens an account |
| **Decision** | a settled question, recorded in the project's files, with no code | which database the product uses; which language the backend is written in |

The kind is the human's decision, made when the item is placed or refined, with a recommendation. Only the human changes an item's kind.

### From coarse to ready

Only the items near the top of the roadmap need detail. An item further down can be a single outcome, even a large one. As it comes close to the top, it is refined and, when it is too large, split. Detail is added just in time, so the plan doesn't harden before the product has taught anything.

An item is **ready**, and can become the next feature, when:

- Its kind is decided.
- Its outcome is one sentence, and someone can say how it will be shown done.
- Every item it depends on is delivered.
- None of the size signals below applies.

### Size signals

The method sets no fixed limits: how large a feature can be depends on the project, its team and its risk. A project that wants limits sets them as a practice in its constitution. Whatever the limits, an item is not ready to be one feature when:

- Its outcome needs an "and": it delivers two things that would be valued separately.
- Parts of it could be delivered and used without the others.
- It serves more than one group, or more than one entry point or main flow.
- It needs more than one one-way door, or, for a decision, settles more than one independent question.
- Stopping halfway would leave the product unusable or unreleasable.
- It names a layer or a component ("the data model", "the API") rather than something someone can observe.
- No one can say how it will be shown done.

The same signals apply later. When the requirements or the design show a feature growing beyond its item, it is split rather than built as one.

### Splitting an item

A change is split along what its observers see, never along the layers of the system:

- **By workflow step:** one step of a longer journey at a time.
- **By group or role.**
- **By rule or variation:** the main case first; other business rules, inputs or formats later.
- **Main flow first:** the less common cases later, as long as each slice handles its own failures safely.
- **Read before write,** or **manual before automated.**
- **Simple before complete:** one option, one channel, one integration or one tool first, more later.
- **Step by step:** one part of the system or one step of a migration at a time, keeping it working after each.
- **Decide first:** when an unknown is what makes the item large, a decision item that settles it comes first.

A decision is split into one question per item.

Each piece becomes an item of its own, with its own kind and outcome, and the original is closed as split.

### The first items

In a greenfield project, the first item is usually a **walking skeleton**: the thinnest slice that delivers one small outcome a user can observe, end to end, through the real structure of the system and the real release path. It settles the foundational choices once, so the items after it only add behaviour.

In a brownfield project, the items come from the gaps between the current and the planned capabilities in the product description, from known debt, from open questions the product or architecture description carries, as decisions, and from any existing backlog, brought in as candidates that point back to it rather than copied.

### Who changes it, and when

| When | What changes |
|---|---|
| Onboard | The first roadmap: the planned capabilities sliced into items, the first ones ready, the order approved by the human. |
| Any time, outside a feature | Items are refined, split, placed, reordered or dropped. The kind, the order, the placing and the dropping are the human's decisions. |
| Define, Frame | The feature starts from a ready item. A request that is not on the roadmap, or is too large, is checked and split first, and the remainder is added as candidates. |
| Design | A feature that turns out too large is split with the human, and what is taken out becomes candidates. |
| Document | The delivered item is closed, and the feature's follow-ups are added as candidates. |
| Release | A request, while the handover is open, to defer something becomes a candidate. |

Changes made during a feature are made in its workspace and reach the baseline when the human accepts it, so the human sees them in the handover.

### Keeping it aligned

The roadmap plans the order of change; it never describes the product, the behaviour or the design. An item names, by ID, the capability it advances and the items it depends on. What it means in detail is in the specification of the feature that carries it out. Whether it is in progress is in that feature's state record, not in the roadmap. Once it is delivered, the product description shows the capability as built, and the roadmap shows which feature delivered it.

## 4. The phases

```
   ONBOARD          once per project: the foundational files and the first roadmap
      │
   ROADMAP          any time: refine, split and order the coming items, and decide their kind
      │             ✔ the kind and the order
   ┄┄┄│┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄  every feature: one ready item
      ▼
   CHANGE     DEFINE ──────► DESIGN ──────► BUILD ──────► VERIFY ──────► DOCUMENT ──────► RELEASE
              what & why     how, in tasks   task by task  the whole      docs match      the human
                                                           feature        what changed    accepts
              ✔ brief        [✔ one-way door] ▲             │
              ✔ requirements ✔ design         │             │ blocking problems
                                              └─ fix tasks ◄┘

   DECISION   FRAME ───────► DECIDE ───────────────────────────────────► DOCUMENT ──────► RELEASE
              the question   the choice                                   docs match      the human
              ✔ question     ✔ the choice                                 what changed    accepts
```

✔ = a human approval or decision. [✔ one-way door] = when there is a hard-to-reverse choice. Each feature delivers one roadmap item; Document closes it and adds the feature's follow-ups to the roadmap.

Onboarding runs once per project (section 2), before its first feature. After it, every feature goes through the phases of its kind's path, in order, and each phase starts only when the one before it has finished. A phase always runs the same way, whichever path it is on.

### Paths by kind

The kind of the roadmap item decides which phases its feature goes through. This table is the only place that says so.

| Phase | Change | Decision |
|---|---|---|
| Define | ✔ | — |
| Design | ✔ | — |
| Build | ✔ | — |
| Verify | ✔ | — |
| Frame | — | ✔ |
| Decide | — | ✔ |
| Document | ✔ | ✔ |
| Release | ✔ | ✔ |

A kind that needs something no phase does gets a phase of its own, never a variant of an existing one.

### Starting a feature

A feature starts from a ready roadmap item, usually the first in the order: the human picks it, or brings a request that is checked against the roadmap first (section 5). It gets the next free number and a short name, its own workspace from the latest baseline, and its own folder holding its state and decisions records, which name the item and its kind. Then it enters the first phase of its path.

## 5. Define: what to build and why

**Aim.** To agree with the human on the problem, who has it, what success looks like and exactly what the feature must do, before anyone thinks about how. Everything later is checked against what is agreed here.

**Starts from** the roadmap item, the human's request and, in an existing project, the product description. Nothing about how it will be built.

### Choosing the item

The feature delivers exactly one roadmap item. When the human names one, or asks what is next, it is the first ready item in the order. When the human brings a request instead, it is matched to an item; if there is none, it is checked against the readiness criteria (section 3). An item or request that is too large is split before the feature opens: the human chooses the piece to build, and the rest is added to the roadmap as candidates.

### Discover: the question loop

1. Work out what must be known to write the brief and the requirements.
2. Anything the files or outside research can answer is not asked.
3. Every other question whose answer would change the brief or the requirements goes to the human.

The loop has no fixed number of rounds. It ends when nothing important is left open, or when the human says to use the recommended answers, in which case they stand.

### The brief

The problem, who has it, how success is measured, the smallest valuable slice, and what is out of scope. The scope may narrow the item, never widen it; what Discover adds beyond it goes to the roadmap as a candidate, unless the human decides to change the item. What is still unknown and isn't the human's to decide is recorded as an assumption.

The human reviews and approves it. If they ask for changes, it is revised and put to them again.

### The requirements

Written from the approved brief:

- **Requirements** (`REQ-nn`), each with **acceptance criteria** (`AC-nn.m`) that anyone could check without asking.
- **Qualities** the feature needs (`NFR-nn`), each observable and measurable, with how it will be verified.

Everything is written as behaviour that whoever the feature serves can observe, never as construction: how users or callers interact with what is built, or, for a change to how the product is built or run, what its developers or operators see, such as a command, a check or a start-up behaviour. A technology appears only as a constraint the human has set. The human approves them the same way as the brief.

**Produces** the brief and the requirements, both approved, and the Discover questions and answers in the decisions record.

**Finished when** both the brief and the requirements are approved. From here on, they are the contract.

## 6. Design: how to build it

**Aim.** To decide how the feature will be built, make sure the approach holds up before any code is written, and break the work into tasks small enough to build and review one at a time.

**Starts from** the approved brief and requirements, the existing code, the foundational files, the existing architecture decisions (ADRs), and any research reports.

### The design and its task list

The design covers the components and interfaces, the data, the technology choices, service levels, capacity and failure modes, and the **task list**: each task with what it delivers, the acceptance criteria it covers, its technologies and its dependencies.

- Every requirement and quality is covered by some component or interface.
- Every acceptance criterion is covered by some task.
- Architecturally significant choices get an ADR, and new technologies are added to the stack.
- Technologies the human has fixed in the stack are never changed.

A requirement that can't be met, or that contradicts another, is not worked around: it is a problem in the requirements (section 14).

### One-way doors

Some choices are hard to reverse: the stack, the main datastore, hosting, identity, anything whose reversal would mean a rewrite, or that costs money. These are the human's to make. When the design reaches one, it is settled as a decision (section 13): researched, written up, reviewed for fairness, chosen by the human and recorded in an ADR, and in the stack for a technology. The design continues on that basis.

### The design review

The complete design is reviewed independently (section 13) against everything before it: the approved specification, the research and the decisions already made. The review looks for gaps, contradictions, risky assumptions, unhandled failures, and requirements the design doesn't meet.

### The design approval

The human approves the design and its task list. They may approve it, ask for changes, or decide to rethink the approach.

### The detailed plan

Once the design is approved, the plan says, for each task in the task list, how to approach it: what it delivers, the tasks it depends on, its technologies, the files and interfaces it touches, how it will be tested, what else it could affect, and its risks. It also says where the planned full runs go (section 13, "Checks and evidence"). It contains no code.

The plan is then checked for consistency:

- Every acceptance criterion is delivered by some task.
- Every task names what it delivers, its technologies and its files.
- The dependencies have no cycles.

The plan has no review and no human approval of its own: it is the approved design made concrete.

**Produces** the approved design with its task list, any ADRs and stack changes, and the plan.

**Finished when** the design is approved and the plan passes its consistency check.

## 7. Build: one task at a time

**Aim.** To turn the plan into working code, one task at a time, each reviewed before it joins the feature, so that no known breakage is ever integrated and the feature is proved as a whole while it is being built.

**Starts from** the approved design and the plan. A task can start once every task it depends on is integrated. Independent tasks can run in parallel.

Each task goes through three steps:

1. **Implement.** In its own workspace, created from the feature workspace, the task is built together with the tests that show its acceptance criteria hold, following the constitution's practices and the stack. Each test names the acceptance criterion it proves. A criterion that no test can reasonably check, such as following written instructions on a fresh setup, is left to a recorded inspection in Verify, and the task says so. The task is done when its targeted tests and the quick level pass (section 13, "Checks and evidence"). Documentation the change affects is noted for Document.
2. **Review.** The change is reviewed independently (section 13) against the task, its acceptance criteria, the design and the constitution. Blocking findings are fixed and the change is reviewed again, until it is approved. If the plan turns out to be what's wrong, the task goes back to the plan.
3. **Integrate.** The approved task is integrated into the feature workspace, with quick evidence for the integrated code. If the task broke something, the integration is undone and the task goes back to be fixed.

At the points the plan sets, a **planned full run** checks everything integrated so far, while other tasks go on.

If the design or the plan turns out not to work in practice, the build doesn't improvise: the task waits while the design or plan is corrected (section 14). A requirement that turns out wrong or untestable is a problem in the requirements.

**Produces** code and tests, integrated task by task into the feature workspace, and notes on the documentation affected.

**Finished when** every task is reviewed and integrated into the feature workspace, and no planned full run is pending or has a failure still open. The full proof of the finished feature belongs to Verify.

## 8. Verify: the whole feature

**Aim.** To confirm that the feature as a whole does what the requirements say, independently of how each task was built.

**Starts from** the feature workspace with every task integrated.

1. **Full check.** The finished feature has full evidence (section 13, "Checks and evidence"): evidence that holds is used, and otherwise every check the project has runs against the feature workspace. The results are recorded as evidence, together with the traceability matrix showing which test proves each acceptance criterion. A criterion that no test can reasonably check is shown by a recorded inspection: what was done, and what was observed.
2. **Feature review.** The whole feature, all its changes against the baseline, is reviewed independently (section 13) against the requirements, the design and the evidence.

If the full check fails or the review finds blocking problems, each becomes a **fix task**, added to the task list and the plan. Fix tasks go through Build like any other task, and then Verify runs again. A problem that lies in the requirements, not the code, is a problem in the requirements (section 14).

A quality that cannot be verified in the environment available is recorded as unverified, with the reason, and put to the human: they accept verifying it later, as a recorded risk, or provide what is needed. It never passes silently.

**Produces** the evidence (check results and the traceability matrix) and the feature review.

**Finished when** the full check passes, every acceptance criterion has a passing test or a recorded inspection that shows it holds, and the feature review has no blocking findings.

## 9. Document: the docs match what changed

**Aim.** To bring the project's documentation in line with what the feature changed: what was built, and what was decided.

**Starts from** everything the feature produced: its approved specification or question, its design and plan, its research reports and ADRs, its evidence, its code, and the documentation impact noted along the way; and the documentation catalogue.

Three kinds of documentation are updated, to describe what was built and decided, not what was planned:

- The foundational files that describe the product and the architecture.
- Every document in the documentation catalogue whose update triggers match what the feature changed, keeping the structure each one requires.
- The rest of the project's own documentation that the documentation impact names.

It also brings the roadmap up to date: the item the feature delivered is closed, and the feature's follow-ups (deferred open questions, scope exclusions worth a later feature, work reported but not done, rejected minor findings worth revisiting) are added as candidates, so that they reach the baseline with the feature and the human sees them in the handover.

Every decision the feature settled, whether a one-way door or the feature's whole purpose, is brought into the foundational files it affects (the stack, the constitution, the product or the architecture description), which point to its ADR. Work a decision calls for that the feature doesn't build is added to the roadmap as a candidate.

A required document that cannot be updated with the information available is put to the human, never skipped.

**Produces** updated documentation and an updated roadmap.

**Finished when** the documentation describes what the feature built and decided, and the roadmap shows the item delivered and holds the follow-ups.

## 10. Release: the human accepts

**Aim.** To hand the finished feature to the human for acceptance, with everything they need to decide, and to close the feature once it is accepted.

**Starts from** a feature that has finished Document, with nothing waiting for the human.

1. **Bring the feature up to date.** The feature workspace is updated from the latest baseline, as the project's version-control practices say, so that it is checked on top of what is accepted now. Conflicts or failures go back to Build as fix tasks; Release never fixes code.
2. **Release chores.** Whatever the project's practices or its documentation catalogue require for a release, such as a version bump, a changelog entry or release notes, is done. The method itself requires none. Then what is handed over must have full evidence (section 13, "Checks and evidence"): if the update or the chores changed anything a check reads, the checks run again.
3. **The handover.** The feature is handed over to the human as the project's version-control practices say ([artifacts.md](artifacts.md), section 9). Its description says what the feature does or decided; links to what it was specified and carried out from (its brief and requirements or its question, and its design, research reports and evidence, as it has them); lists the decisions the human made and the ADRs; states what the human takes on by accepting it (assumptions, open risks, unverified qualities, known failures); names the documentation updated and the roadmap item it delivers, with the follow-ups added; and says how to try it, when there is something to try.
4. **While it is open.** A check that fails on the handover goes back for fix tasks, as in Verify. The human's comments on it are their input: a fix within the approved approach becomes a fix task, a change to what the human approved goes back to the phase that approved it, a request to defer something becomes a roadmap candidate, and a question is answered.
5. **Closing.** Once the human accepts it, the feature is done, and its roadmap item, closed in the feature workspace, is delivered in the baseline. Its workspace is cleaned up as the project's practices say.

Deploying is the project's own process, after the acceptance; it is not part of the method.

**Produces** the handover, and, once the feature is accepted, the closed feature.

**Finished when** the human accepts the feature into the baseline. Accepting it is always the human's act. If the human rejects it, or wants something different instead, that is a decision for them to make, not a guess.

## 11. Frame: the question to settle

**Aim.** To agree with the human on exactly what question a decision item must settle, and how the answer will be judged, before any research is spent on it. Everything later is checked against what is agreed here.

**Starts from** the roadmap item, the human's request, and the foundational files, the ADRs and the earlier features that touch the question.

### Choosing the item

As in Define, the feature delivers exactly one ready roadmap item, and a request is matched to an item or checked against the readiness criteria first. A request that holds more than one question is split first.

### Discover

The same question loop as Define, aimed at what the question needs: why it must be settled now, what it blocks, what the answer must establish, what every option will be judged on, and what limits the choice.

### The question

Written from the item and the answers, from its template:

- The question, in one sentence, and the decision it settles.
- What waits for the answer.
- What "answered" means: what the answer must establish to be useful.
- The criteria every option will be judged on, each traced to the project's files or the human's answers.
- The constraints: what is fixed, the budget, regulation, deadlines.
- The options already known, with none favoured.

It says nothing about which option is better. The human approves it the same way as a brief: they may approve it, ask for changes, or rethink the request.

**Produces** the approved question, and the Discover questions and answers in the decisions record.

**Finished when** the question is approved. From here on, it is the contract.

## 12. Decide: the human chooses

**Aim.** To settle the approved question: the human chooses from a fair comparison of every viable option, and the choice is recorded where the project will find it.

**Starts from** the approved question, the foundational files and the ADRs.

The question is settled as a decision, with the approved question as its starting point: its criteria are the ones the research and the write-up use, and the fairness review judges the write-up against it.

If the research shows the question can't be settled as asked (it rests on a wrong premise, or depends on another open question), it goes back to Frame, and the human approves the change.

**Produces** the research report, the reviewed write-up, the human's choice in the decisions record, and its ADR.

**Finished when** the human has chosen and the ADR is written. The decision reaches the foundational files in Document.

## 13. Shared activities: review, research, decisions, and checks and evidence

Review, research, decisions, and checks and evidence are not phases of their own. Phases call on them, and they follow the same rules wherever they happen.

### Review

**Aim.** To judge a piece of work against the sources it was built from, independently of its author, before anything is built on it.

**Where it happens:**

| Review | What is reviewed | Judged against | Phase |
|---|---|---|---|
| Design review | the complete design and its task list | the approved specification, the research, the decisions already made, the foundational files | Design |
| Fairness review | the write-up of a decision | the research report, and the requirements or the approved question | Design, Decide |
| Task review | the change a task makes | the task in the plan, its acceptance criteria, the design, the constitution | Build |
| Feature review | the whole feature: all its changes against the baseline | the requirements, the design, the evidence | Verify |

**Independence.** The review receives the work and its sources, never the author's explanation or reasoning. It judges against the sources, not against preferences, and a decision the human made is challenged only with new evidence. It never edits what it reviews.

**Findings.** Each finding has an ID, a severity, where it is, what is wrong, the evidence, and the recommended fix:

- **Blocking:** the work is wrong or unsafe and must change. A blocking finding without concrete evidence is minor.
- **Minor:** worth fixing, but doesn't hold the work up. Anything that adds scope is minor.

**Verdict and answers.** A review ends with a verdict: `approve` when nothing is blocking, `changes-required` otherwise. Every finding is answered, one answer per finding: fixed, which bumps the artifact's version, or rejected with a reason grounded in the requirements, a decision already made, or evidence. A disagreement that survives a revision goes to the human.

**Rounds.** After a revision, the next round first checks whether each earlier finding is resolved, then looks only for problems the revision introduced. If the rounds stop converging, with the same blocking findings coming back or new ones appearing each round, the review goes to the human, who decides how to proceed.

**Findings outside a review.** Any phase that finds a defect in an artifact it is not producing records it as a finding in a review file of its own, and keeps going if it can. The finding is answered the same way.

**Produces** a review file for each round, and the answers to its findings.

**Finished when** the verdict is `approve`, or the human decides how to proceed.

### Research

**Aim.** To answer a question that needs knowledge from outside the project's files, with evidence, so that a decision rests on facts rather than guesses.

**Where it happens:** in any phase. For example, the domain, the users, the market or a regulation during Discover; the options for a one-way door, or how a technology behaves, during Design; how a library behaves during Build.

**Independence.** Research informs a decision; it never makes one. For a choice, every viable option is compared with the same depth and the same criteria, whichever option the work leans towards. Facts are cited, inferences are marked as such, and confidence is stated.

**Steps:**

1. State the question, the decision it informs, and what "answered" means.
2. Gather the evidence: sources, the existing code, anything tried out.
3. Record each finding with its confidence.
4. For a choice, compare every viable option on its fit with the requirements and qualities, the evidence, its cost, the cost of reversing it, and its risks.
5. Give the answer with an overall confidence, and a recommendation only when one was asked for, marked as such.
6. State what is still unknown, and how it could be established.

**Produces** a research report, which the work that asked for it cites.

**Finished when** the question is answered with a stated confidence, or what cannot be established is stated, with how it could be.

### Decision

**Aim.** To settle a hard-to-reverse choice fairly: the human chooses from a comparison of every viable option, made without leaning towards any of them.

**Where it happens:** in Design, when the design reaches a one-way door; in Decide, where it settles the approved question of a decision item.

**Steps:**

1. **Research** compares every viable option with the same depth and on the same criteria: the requirements and qualities in Design, the approved question's criteria in Decide.
2. **The write-up**, as an entry in the decisions record: what is being decided, what it blocks, every option with its pros, cons, fit and cost of reversal, and a recommendation marked as not binding.
3. **A fairness review** of the write-up: every viable option present, all judged evenly, the cost of reversal stated honestly, and the recommendation following from the evidence.
4. **The human chooses,** and their choice is recorded as the answer.
5. **The record:** the choice gets an ADR, and a technology choice is recorded in the stack.

**Produces** a research report, the reviewed write-up, the human's choice, and an ADR.

**Finished when** the human has chosen and the ADR is written.

### Checks and evidence

**Aim.** To know that the work does what it should and breaks nothing, by running the checks each change calls for, once, and keeping the result as evidence for as long as it holds.

This section is the only place that says which checks each moment needs. A project's constitution may ask for more.

**The guarantee:**

- No known breakage is integrated.
- Planned full runs prove the feature as a whole while it is being built.
- Nothing reaches the human without a full pass on exactly what they receive.

Between planned full runs, the feature workspace may hold a breakage nobody has seen yet. The baseline is never exposed to it.

**Levels.** The stack lists the commands.

| Level | What it runs |
|---|---|
| **Targeted** | the tests of the change, and of the areas it could affect |
| **Quick** | every check except those the project leaves out for being slow |
| **Full** | every check the project has |

A project whose full level is fast needs no quick level: where quick is asked for, full is used.

**Evidence.** Every quick or full run is recorded with its level, the saved version it checked, the environment where it matters, the result, how long it took, and where its output is.

- **It holds** while the code, the checks and the environment are the same. What counts is the content, not the name of the saved version: an integration that leaves exactly the content already checked needs no new run. The feature's own records, and documents no check reads, don't count.
- **It is stale** as soon as any of them changes. When it can be shown that only some checks read what changed, only those are run again.
- **Evidence that holds is used, not repeated,** whichever phase or feature produced it. A run is repeated only when there is a reason to doubt its result, and the reason is recorded.
- When it isn't clear whether evidence holds, it doesn't.

**What each moment needs:**

| Moment | Needs |
|---|---|
| Build starts | full evidence for the starting point |
| A task or a fix is finished | targeted and quick |
| A task is reviewed | the task's evidence, and any targeted check the reviewer chooses to run |
| A task is integrated | quick evidence for the integrated code |
| A planned full run | full |
| Verify | full evidence for the finished feature |
| Handover | full evidence for exactly what is handed over |

Any change to the code, whenever it is made, needs the evidence of the moment it belongs to. That includes a minor fix made after an integration, and a release chore. A feature that changes nothing a check reads, such as most decisions, needs no run.

**Planned full runs.** The plan places them:

- Right after a task whose failure would be costly or far-reaching, such as a migration, security, or a foundation other tasks build on.
- Otherwise, after at most four tasks integrated since the last full run, unless the constitution sets another number.

A planned full run checks a saved version, so other tasks go on meanwhile, unless running them together would make the results unreliable. The finished feature needs none of its own: Verify covers it.

**When a check fails:**

| Cause | What happens |
|---|---|
| **The change** | It is fixed before it is integrated. When a planned full run finds it, nothing more is integrated until the cause is found; then the task responsible is undone or fixed. |
| **It already failed before** | It is recorded as a known failure, and doesn't block. |
| **An unreliable test** | It never counts as a pass. If the feature introduced it, the feature fixes it; otherwise it is recorded as a known failure and becomes a candidate in the roadmap, so that it is fixed. |
| **The environment** | The run proves nothing, and is repeated once the environment works. |

A cause is shown, never assumed. Until it is, the failure is treated as caused by the change.

**Produces** the evidence, in the state record ([artifacts.md](artifacts.md), section 7.6) and, for Verify, in the evidence file.

**Finished when** the moment has the evidence it needs.

## 14. What can happen at any point

### A problem in an artifact

A defect found in an artifact, in a review or during other work, is recorded as a finding in a review file, and the work goes on if it can. The artifact is then corrected, or the finding is rejected with a reason, one answer per finding. If the disagreement survives, the human decides.

### A change to an approved artifact

Fixing a problem, or the human changing their mind, can change an artifact that was already approved. It is revised and its version goes up, so every artifact built on the older version becomes stale and is checked again.

- A fix within what the human approved needs no new approval.
- **A change to the scope, the intent or the approved approach goes back to the human for approval** before the work built on it continues.

### Outside knowledge

Any question needing outside knowledge (the market, regulation, the domain, how a library behaves, the options for a technology decision) can be researched at any point, as section 13 describes. Research informs a decision; it never makes one.

### A question only the human can answer

Any decision that belongs to the human is put to them with a recommended answer, and their answer is recorded in the decisions record. Work that doesn't depend on the answer can go on in the meantime.

## 15. Reference

### Every step in order

Which phases each kind of item goes through is in section 4, "Paths by kind".

| Phase | Step | Starts from | Produces | Ends with |
|---|---|---|---|---|
| Onboard (once) | Foundational files | the human's description, existing documents, the repository | the foundational files, the first roadmap, readiness verdict | READY, or READY WITH CAVEATS |
| Roadmap (any time) | Refine, split, order | the product description, the roadmap, delivered features | ready items, with their kind, in order | **human decides the kind and the order** |
| Define | Choose the item | the roadmap, the request | the item, split first if too large | one ready item |
| | Discover | the request, the product description, earlier answers | questions and answers in the decisions record | nothing important open, or "use the recommendations" |
| | Brief | the request, the answers | brief | **human approval** |
| | Requirements | the approved brief | requirements | **human approval** |
| Design | Design and task list | brief, requirements, code, foundational files, ADRs, research | design, ADRs, stack changes | a complete design |
| | One-way door (when needed) | the choice, the requirements | a decision (section 13) | **human decision**, then an ADR |
| | Design review | the design and everything before it | review file | approval |
| | Design approval | the design, its task list, open findings | — | **human approval** |
| | Plan | the approved design | plan | consistency check clean |
| Build, per task | Implement | the task, its criteria, design, constitution, stack, code | code and tests in the task workspace | targeted and quick checks pass |
| | Review | the change, the task, its criteria, design | review file | approval |
| | Integrate | the approved task | the task integrated into the feature workspace | quick evidence for the integrated code |
| Build, as planned | Planned full run | the tasks integrated so far | full evidence | every failure explained and resolved |
| Verify | Full check | the feature workspace | evidence, traceability matrix | — |
| | Feature review | the whole feature, the evidence | review file | no blocking findings, or fix tasks back to Build |
| Frame | Choose the item | the roadmap, the request | the item, split first if it holds more than one question | one ready item |
| | Discover | the request, the foundational files, earlier answers | questions and answers in the decisions record | nothing important open, or "use the recommendations" |
| | Question | the request, the answers | question | **human approval** |
| Decide | Decision | the approved question | a decision (section 13): research report, reviewed write-up, ADR | **human decision**, then an ADR |
| Document | Documentation | everything the feature produced, the documentation notes | updated documentation and roadmap | docs match what was built and decided, item closed |
| Release | Update and release chores | the documented feature, the latest baseline | updated workspace, version or changelog if required | full evidence for what is handed over |
| | Handover | the updated feature workspace | the handover | **the human accepts** |
| | Close | the accepted feature | the feature done | feature closed |
