# Agent instructions template for a mathematics project

<!-- Copy this file to the root of your project under the file name your
     agent reads (AGENTS.md for Codex, CLAUDE.md for Claude Code, etc.) and
     edit the bracketed parts. Keep it short. It holds stable boundaries,
     never mathematical progress. -->

## The mathematical unit

- **Object:** [e.g. <class of objects> in <field>, characteristic <…>]
- **Quantifiers and range:** [e.g. all objects of the stated type with
  <parameter> in <range>]
- **Long-term goal (result-neutral):** Determine [the sharp boundary /
  classification / mechanism] of [object] under [range]. If the candidate
  statement is false, give a structural counterexample and the correct
  replacement boundary.
- **Authoritative entry point:** [`README.md`, or `papers/<title>/` once
  it exists]
- **Not in this unit:** [adjacent problems that belong elsewhere]

## Before acting

Read this file, `README.md`, the notes directly relevant to the current
question, the active paper if any, and `git status`. Do not overwrite
uncommitted edits.

Answer three questions before running anything:

1. Which mathematical judgment will this change?
2. Which outcomes would make the next step different?
3. What is the cheapest direct observation that distinguishes them?

If no outcome changes the next action, do not run it.

## Layers

- **Permanent:** `notes/`, `computations/` (only load-bearing,
  parameterised by mechanism), `papers/`, `releases/`. Only things that
  change a mathematical judgment or support a public deliverable.
- **Disposable:** `scratch/` — gitignored. Everything exploratory. May
  be deleted at any time.

Do not create: `proofs/`, claim ledgers, `evidence/`, `NOW.md`, status
pages, backlogs, run manifests, audit reports, per-round handoffs.

## Notes

- Create a note only for a permanent mathematical result: a theorem, a
  counterexample, a corrected conjecture, a reusable reduction, a scoped
  route closure, or a literature theorem that changes the route.
- Number by discovery order; link the notes actually used, corrected, or
  refuted.
- State the precise object and quantifiers, the load-bearing argument,
  what follows, and what does not follow.
- Mathematical language only. No `PASS`, `blocked`, `status:`, tool
  names, or session names. A mathematician who does not know an agent
  exists must be able to read it.
- Once cited downstream, a note's path and content are stable. A changed
  conclusion is a new note that links the one it corrects.

## Pulses

One session decides one finite proposition. The delegation states the
proposition, the outcomes that change the next step, the cheapest
discriminating observation, the stop condition, and the adjacent problems
not to enter.

Adjacent parameters are new problems. Do not go from p to p + 1 unless
the answer would immediately change the main theorem, the counterexample
boundary, or the active paper.

Stop on: proof, counterexample, strict reduction, scoped route closure,
a clearly new obstruction, or when no cheaper observation changes the
decision. Report which.

## Computations

Exploration stays in `scratch/`. Promote a computation only when it
bears weight in a stated conclusion; use one driver parameterised by the
mathematical mechanism, not one script per parameter. Freeze the proof
bundle (entry point, source, tool versions, parameters, raw output,
reproduction command, scope) once, at promotion. Row counts, passing
tests, and `unsat` do not prove coverage.

## Literature

Write the problem independently first. Search before freezing a route
and before promoting a manuscript. A tool such as
[Corpus Atlas](https://github.com/Li-Hongmin/corpus-atlas) may be used
as a reference for these searches; it is optional, not required. If a
known theorem covers the claim, cite it and keep only what is new.

## Audit and gates

- Before a manuscript note is promoted, a fresh session with only the
  manuscript audits it (`templates/audit-prompt.md` in the method repo).
- Do not grade your own results against journals.
- Publishing, sending to collaborators, submitting, and asserting
  priority are human decisions. A prepared package is not "sent".
- The paper carries an AI-use disclosure statement.

## Reporting

Report only: which mathematical judgment changed, the weakest step, the
remaining boundary, and the next candidate questions. No progress cards.
