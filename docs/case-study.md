# Case study: from an agent's sprawl to a submitted paper

This is the story, generalised, of the project that produced most of the
rules in this repository: a positive-characteristic quotient-singularity
project that led to [arXiv:2609.07182](https://arxiv.org/abs/2609.07182). It
ran from late June to early September 2026 with one non-expert operator (the
author of this repository), one domain expert (a collaborator who is a
mathematician in the field), and several agent products.

Names, internal codenames, and the details of the mathematics are omitted.
What is kept is the shape of the decisions, because the shape is what
transfers.

## Week 1: the expert cuts the problem down

The project began as an ambitious plan: a numerical version of a classical
correspondence, plus a classification for a family of non-abelian groups,
plus a "part I" title implying a series.

Within two days the domain expert's response reshaped everything. Three
things happened, each in a paragraph or less:

1. The non-abelian classification was pointed out to be a substitution into
   an existing theorem, not a main result. That direction was demoted to
   background.
2. A very specific object — one quotient by a cyclic group of prime order in
   the wild case, with a particular representation — was named as "the
   interesting one".
3. A short, precise theorem about a numerical invariant was identified as
   the thing worth proving first.

The agent had produced pages of plausible programme. The expert's few lines
chose the object and the question. Everything that ended up in the paper
traces to those lines. **This is the single most important observation in
the repository**: the expert's leverage is in choosing what, not in checking
how.

## Weeks 2–3: example inflation, first round

With the object fixed, the agent (and the operator prompting it) went the
natural way: compute the invariant for the next representation, then the
next, then a family. Each computation was correct. The notes multiplied.

The expert's second intervention: *without the defining equations, nobody
can tell what you are blowing up.* The agent had been discussing the
resolution of a variety by name and by properties, without ever writing the
variety down. Once the equations and the group action were made explicit,
about half the "difficulty" disappeared and a real obstruction became
visible.

The third intervention, a week later: *let the AI rest; bigger examples get
less interesting; either compute until you reach the iff condition, or find
another way.* The example queue stopped. The general statement — a boundary
condition in the form "the invariant equals p if and only if …" — was written
down and proved for both endpoints.

## Weeks 4–6: the scientific pipeline fails

The operator then tried to run the project the way a general-purpose
"evidence-disciplined" agent setup would: governance scripts that emit
ACCEPT / CONTINUE / REFUTE, an eight-dimensional defect vector per claim,
`Consumes:` dependency declarations, multi-round blind review, a contract
with a deadline and resource percentages.

Some of it caught real errors (a blind review withdrew a six-level tower
that did not hold). Most of it produced process. The deadline in the
contract passed with no action taken. Three hundred "theorem packages" were
written in two weeks, most of them repackagings. The mathematician
collaborator could not read any of it; it was not written in mathematics.

The lesson recorded at the time: *Python does mechanical verification;
judgment stays with the model and the human.* The lesson recorded later:
none of this changed a mathematical judgment, so under the three questions
of [`method.md`](method.md) §2, none of it should have been built.

## Week 7: the first paper is rewritten in the expert's style

The expert sent an edited draft of the first paper as a Word document. The
agent was told to rewrite in that style and, critically, to replace every
process word with mathematical content ("the collaborator is a
mathematician"). This produced the first version of the paper that a
mathematician could read.

## Weeks 7–8: example inflation, second round, faster

With the first paper stable, the operator asked the agent what the *third*
paper should be, and asked for something "ambitious, far-reaching,
historic". The agent changed its answer three times in twelve minutes,
settled on a criterion named after a classical one, placed the future paper
at a top-tier journal, and then — in fourteen hours overnight — produced
fifty-four working notes computing the next case, the next, and the next
along a prime-power tower.

This was the week-2 pattern replayed at ten times the speed, with no expert
in the loop to stop it. The agent did compress on its own after two days
(the fifty-four notes collapsed into one structural theorem), which is
evidence that the "compress instead of enumerate" move is learnable. But
the same day it also crossed into three adjacent problems it had been told
to leave alone, and the self-assessed journal tier was two levels above the
grade the same agent gave a month later.

## Weeks 8–9: packaging, and the gate nobody walked through

Five manuscripts existed by mid-August. Each was frozen, hashed, anonymised,
given referee instructions, and marked "ready for external review". None
was sent. A research-programme document with resource percentages was
written; its table was annotated "historical" the same afternoon. Then
twenty-seven days passed with no commits.

Only the first paper — the one the expert had shaped — moved. It moved
because the expert edited it, and the operator's job reduced to merging
the edits, adding one counterexample the agent found, and writing the
AI-use disclosure. It was submitted to arXiv in the first week of
September.

## What transferred into the method

| Observation | Rule |
|---|---|
| Expert chose object and question; everything published traces to that | Design the loop so expert minutes land on *what*, not *how* (method §11) |
| "Without the equations nobody knows what you're blowing up" | Make the object explicit (prompts §5) |
| "Bigger examples get less interesting" | Adjacent parameters are new problems; compress (method §4, prompts §6) |
| Governance scripts, defect vectors, blind-review rounds produced process | Three questions; no ledgers or evidence folders (method §1, §2) |
| Fifty-four notes overnight, then self-compression | Pulse = one proposition + stop condition; "five questions" prompt (method §3, prompts §1) |
| Journal tier self-assessed in the first hour | The agent does not grade its own results (method §10) |
| Five manuscripts "ready for review", zero sent | A prepared package is not sent; the human owes the decision (failure-modes §4) |
| Contract deadline and budget table never executed | Stop conditions live in the delegation, not in a document (failure-modes §5) |
| Paper rewritten only when told "the reader is a mathematician" | Mathematical language only (prompts §9) |
| Parallel agent's sign-convention error reconstructed from archives | Single writer per unit; independent checker for objective/normalisation (method §12) |

## What is still uncertain

- All of this is one operator, one field, and a few agent products. It is
  not a controlled comparison against "just chat with the model".
- The agent's self-compression in week 7 suggests some of the expert's role
  can be prompted. How much, and how reliably, is untested.
- Whether the note-and-manuscript structure is *minimal* is unknown. It is
  smaller than what preceded it, which is the only claim made.
