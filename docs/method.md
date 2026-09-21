# The operating method

This document is the core of the repository. It describes how to organise a
mathematics project so that an AI agent can work on it for days or weeks
without the workspace filling up with activity that is not mathematics.

It is written as instructions, but every rule here was extracted from a
retrospective of real projects, not designed in advance. Where a rule came
from a specific failure, [`failure-modes.md`](failure-modes.md) names it.

## 1. What the workspace is for

The workspace permanently keeps only what changes a mathematical judgment or
supports a public deliverable. Files, worker sessions, parameter grids, test
counts, audit rounds, and hours of runtime are not results.

### The permanent mathematical layer holds

- a stable description of the mathematical unit (object, quantifiers, scope)
  and its authoritative entry point;
- theorems, counterexamples, corrected conjectures, reusable reductions, and
  scoped route closures, each as a numbered note;
- the parameterised program behind any computation that bears weight in a
  stated result, frozen once when the result is promoted;
- the terminal manuscript note, the paper, and real outgoing releases.

### The disposable execution layer holds

Temporary derivations, agent transcripts, exploratory code, per-parameter
output, and unpromoted solver results. This lives in `scratch/`, is
gitignored, and may be empty. If a session produces no permanent mathematical
result, it may leave no file behind at all.

### Do not create

`proofs/` directories, claim ledgers, `evidence/` folders, `NOW.md` or any
mutable status page, backlogs, run manifests, audit reports, or per-round
handoff documents. Proofs live in notes and papers. Git holds ordinary
history. State is recovered from the notes themselves (section 6).

Each of these was tried. Each either drifted out of sync with the mathematics
or, worse, became the thing the agent optimised.

## 2. Before acting: three questions

Read the project's `AGENTS.md`, the stable `README.md`, the few notes that
bear on the current question, the active paper if any, and `git status`.
Do not overwrite uncommitted human edits.

Then answer, in writing if the answer is not obvious:

1. **Which mathematical judgment will this change?**
2. **Which possible outcomes would make the next step different?**
3. **What is the cheapest direct observation that distinguishes them?**

If every outcome leads to the same next action, do not run it. A problem that
fits in one session with no reuse value does not need project structure.

This filter is the single most effective rule in the method. It kills
"let me also check p = 11" when p = 7 already decided the route, and it kills
"let me build a checker" when a three-line hand argument settles the case.

## 3. Goals

Use three levels. Confusing them is a reliable source of drift.

### Long-term mathematical goal

Stable, result-neutral, tied to an object and quantifiers rather than to a
proof route. Lives in the unit `README.md`. The recommended form:

> Determine the [sharp bound / classification / mechanism] of **[object]**
> under **[quantifiers and range]**. If the candidate statement is false, give
> a structural counterexample and determine the correct replacement boundary.

Not "prove Conjecture X". Not "run all parameters up to 50". Write the true
boundary to be determined, not the conclusion you hope for.

When choosing between long-term directions, five criteria serve as a north
star (they compare *directions*; no single lemma needs all five):

- resolves or decisively advances a recognised problem;
- yields a transferable method rather than handling one isolated object;
- covers a large class of objects or unifies scattered phenomena;
- produces non-trivial consequences for wider questions;
- is reliably argued, conceptually clear, and explicable to a mathematician
  in a neighbouring field.

A narrow lemma is prioritised only when it is the cheapest decisive step
toward a high-value goal.

### Result goal

The next result with independent value: a theorem, a counterexample, a
classification, or a paper. Described by contribution, never by file count or
parameter coverage.

### Pulse question

The single finite proposition to be decided in the current work session.
It exists only in the delegation and disappears when the pulse ends.

### Delegation template

A pulse delegation states, separately:

```text
Long-term goal (why this matters):      <result-neutral, one sentence>
Authoritative inputs:                   <notes / paper sections to read>
Do not enter:                           <adjacent problems excluded this round>
This pulse decides:                     <one precise proposition, with quantifiers>
Outcomes that change the next step:     <mutually exclusive list>
Cheapest discriminating observation:    <what to actually do first>
Stop when:                              proof | counterexample | strict reduction
                                        | scoped route closure | no cheaper
                                        discriminating observation exists
Write to the permanent layer only if:   <which outcome earns a note>
```

Phrase the task as "determine whether it holds; if not, give a counterexample
or the correct boundary" — never as "prove it".

## 4. Pulses

A pulse is one bounded session on one finite proposition. When resuming:

- the user's latest instruction, the unit README's entry point, the few notes
  directly relevant, and the active paper are authoritative;
- a cutover note (section 6) is historical background only;
- the highest-numbered note is not automatically the current truth — follow
  the explicit mathematical links.

Within a pulse, choose the cheapest discriminating observation by expected
decision value over time and engineering cost. Legitimate moves: prove, find
a counterexample, reduce strictly, close a route with a stated scope, wait
for external feedback, or do nothing. Chain several steps only when the
current result immediately unlocks another cheap and decisive one.

**Adjacent parameters are new problems by default.** Enter `p + 1` in the
same pulse only if its answer would immediately change the main theorem, the
counterexample boundary, or the active paper. Otherwise return to the goal
level and choose again. Do not let `p` become `p + 1` because the worker is
idle.

`unknown` means "current observations do not distinguish the outcomes". Stop
immediately on a proof, a counterexample, a strict reduction, a scoped
closure, or a clearly new obstruction. Also stop when no cheaper observation
would change the decision.

## 5. Notes: the permanent record

Notes are numbered by order of discovery. Links express mathematical
dependence. A note is created only when a permanent mathematical result
appears — an exploration, a parameter grid, or a round of agent work is not a
note.

Each note states at minimum:

- the precise object and quantifiers;
- the load-bearing argument or evidence;
- what follows and what does *not* follow.

Write in mathematical language. Not `status: blocked` but "the proof is
incomplete at the compactness lemma". Not `PASS` but "the proposition is
proved under the stated hypotheses". Not `finite-supported` but "verified
exhaustively for n ≤ 12; the general case remains open".

Once a note is cited downstream, its path and mathematical content stay
stable. Typos and navigation links may be fixed in place. A change to a
conclusion or hypothesis is a *new* note that explicitly links the one it
corrects; the old note gets a one-line pointer at the top.

When a set of notes forms a complete story, write a **manuscript note**: a
paper-shaped synthesis that links every upstream note it uses. After an
independent mathematical check (section 9) it is promoted to
`papers/<actual-title>/`, which becomes the authoritative text. The manuscript
note is frozen and kept; the paper links back to it. Later mathematical
changes go note → revised manuscript note → paper, never directly into the
paper.

Ordinary versions live in Git. Only snapshots that were actually sent,
submitted, or published go in `releases/<date-event>/`, each with a one-page
`release.md` naming the date, target, source paper, and superseded release.
Never overwrite a release; issue a new one or an erratum.

See [`../templates/result-note.md`](../templates/result-note.md).

## 6. Joining an existing project: the cutover note

Onboarding a project with history is a *bounded restatement*, not a migration
or a re-proof.

1. Pick one mathematical unit and the actual scope of this restatement.
2. Read, within bounds, the current object, load-bearing results, known
   counterexamples, the active paper, directly relevant literature, and any
   conflict that affects the next judgment. Record path groups you did *not*
   cover; do not manufacture a per-file audit.
3. Write `notes/000-cutover-YYYY-MM-DD.md`. It describes what was seen on
   that day. It is not called `current` and does not carry future state.
4. Write it mathematically: object and scope; established results with their
   authoritative sources; refuted statements; claims reported by old records
   but not re-verified (kept explicitly uncertain); active paper; literature
   boundary; map of old sources. No rolling next steps, no task list.
5. Link old content; do not copy, move, or rewrite it for tidiness. Conflicts
   stay explicit; a synthesis note cannot promote them to fact.
6. Freeze the cutover note as soon as scope and evidence levels are stated.
   New findings start at the next number. Load-bearing dependencies always
   link the original proof, stable note, or paper — never the cutover note.

If a mature paper already is the authoritative text, list it as the unit's
entry point; do not reverse-engineer historical notes. Physical reorganisation
happens at most once, only when it reduces real cost for the next phase, and
never without Git history to roll back.

## 7. Computations

Exploratory computation stays in `scratch/`. A computation is promoted only
when it bears weight in a conclusion being written into a note or paper:

- one exhaustive proof uses **one driver parameterised by the mathematical
  mechanism**, not a permanent script per prime, profile, or solver cell;
- per-cell results stay in one run directory; a merged note is written only
  when the whole family yields a reusable theorem or changes a theorem's
  boundary;
- a proof bundle (entry point, transitive source, tool versions, parameters,
  raw output, timing, reproduction command, scope statement) is frozen once,
  at promotion. Do not pre-build it during exploration;
- a general conclusion requires an analytic finitisation, a complete
  structural classification, or a checkable exhaustive certificate. Row
  counts, passing tests, `unsat`, and coordinate boxes do not by themselves
  prove coverage.

A sudden growth in certificate size (27 sets became 153) is a signal to look
for the mechanism, not a reason to build enumeration infrastructure. In the
projects behind this document, the durable move after two adjacent parameters
was always to parameterise the argument rather than write a third table.

## 8. Literature

Write the problem down independently first, then search. This is a logical
order, not a chronological ritual, but it protects against anchoring.

Use [Corpus Atlas](https://github.com/Li-Hongmin/corpus-atlas) as the
companion tool. Two moments justify a search:

- **before freezing a route**: a decision search ("does a known theorem cover
  this range?") or, on entering a field, a frontier map;
- **before promoting a manuscript**: a targeted deep search for the closest
  and possibly stronger results, and for the field's conventional notation
  and theorem organisation.

Stop a frontier map when new papers no longer change the mechanism, method,
contradiction, or key relation. Do not search "on the side" mid-pulse.

If an existing theorem covers the project's claim, cite it precisely and keep
only the genuinely new part. Do not weaken the precedent to preserve a
"breakthrough" narrative. Inside the project, keep only the original theorem,
its full hypotheses, the object correspondence, and the applicability
boundary — not a copy of the PDF library.

## 9. Independent audit

Self-review by the generating session has near-zero marginal value after two
rounds. Before a manuscript note is promoted or anything leaves the project:

- open a **fresh session** (ideally a different model or at least a clean
  context);
- give it only the manuscript, not the derivation history or the author's
  explanations;
- instruct it to break the argument: find the weakest step, check every
  quantifier, construct the smallest example that would violate each lemma.

See [`../templates/audit-prompt.md`](../templates/audit-prompt.md). The
auditor's findings go back to the single writer of the unit, who may reject
them mathematically. The auditor does not edit the manuscript.

Domain experts are a separate and far more valuable channel (section 11),
but they should receive a manuscript that has already survived a cold read.

## 10. Long autonomous runs

When the underlying model can work autonomously for hours or days, do not
micromanage it with high-frequency prompts or stage rituals. Runtime control
shrinks to four load-bearing pieces of information: the final mathematical
goal, explicit completion conditions, boundaries that must not be crossed,
and resource / stop limits. Route choice and execution order are the model's.

Autonomy is not absence of supervision. Intervene only on a mathematical
verdict, a boundary risk, an evidence-level upgrade, a go/no-go trigger, or
when context compression threatens load-bearing definitions. Do not interrupt
for a missing progress report.

If the user explicitly asks for "run to a verdict without me", freeze a short
`SPEC.md` first: main statement with quantifiers; at most three candidate
routes, each with its first decisive observation and a mechanically checkable
go/no-go criterion; budget (may be "unlimited"); exclusions. Only four
terminal states exist — proved (with one independent audit), refuted (with the
corrected boundary), closed with scope, or budget exhausted. Partial results
are recorded as route evidence in `scratch/` or a manuscript appendix; they
are not frozen, graded, or made into separate drafts. Route switches happen
only after a go/no-go fails. Literature searches happen only before freezing
the spec and before the terminal report. The model does not grade its own
result against journals.

## 11. Humans

The expert's role is not to grade output. It is to choose **which question**
and **which object**. In the projects behind this repository, one paragraph
from a domain expert repeatedly did more than a week of agent self-audit. Two
interventions that worked, generalised:

- *"Without the defining equations, nobody can tell what you are blowing
  up."* → Make the object explicit. Write the equations, the group action,
  the coordinates. Half the apparent difficulty was an unspecified object.
- *"Let the AI rest. Bigger examples get less interesting. Either compute
  until you reach the iff condition, or find another way."* → Compress
  instead of enumerate. The next example is not progress unless it changes
  the statement.

Design the loop so that the expert's minutes land on these decisions.

Human gates that never move to the agent: publishing, sending to a
collaborator, submitting, asserting priority. A prepared package, a shared
folder, or a frozen manuscript is not "sent". The paper carries an AI-use
disclosure statement describing what the agents did and what the humans
verified.

## 12. Optional multi-agent work

Use several agents only when the user asks for it and when there are
genuinely independent, complementary directions whose answers could change
the same decision — typically at most two, e.g. one attempting a construction
and one hunting a counterexample. Agents do not co-edit the same text and do
not promote permanent files; a single writer merges after acceptance.

A controller does not redo the agents' proofs, but it must understand the
precise statement, the weakest interface, and the evidence level, and it
checks only the interfaces that would change the accept / repair / wait / stop
decision. Once one result determines the route, cancel the branches that can
no longer change it. Concurrency width is not a capability metric.

Acceptance has four items: the precise conclusion and quantifiers; the
weakest load-bearing step; whether the result is a proof, a counterexample, a
strict reduction, a scoped closure, or a lead; and the remaining boundary.

## 13. Checking boundaries

During exploration, check only the current argument or computation. Before a
paper goes out, check everything reachable from the paper text — load-bearing
notes, citations, computations, build, layout — and nothing else. Do not
expand into `scratch/` or unrelated history. Tidying, re-checking, packaging,
and method maintenance do not count as mathematical results.

## 14. How the method itself changes

The method learns on three scales: current mathematical understanding changes
on a counterexample, proof, or literature hit; the problem form or attack
direction changes when an action no longer discriminates between routes; the
general method changes only when the same failure recurs across independent
projects. One failure produces a local fix, not a new rule. Structure is added
only after a real recurring burden appears, and removed when it stops paying.
