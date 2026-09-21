# Prompt patterns: thinking like a mathematician on purpose

The observation behind this file: a large part of what looks like
mathematical genius is *method*, and method can be prompted. The patterns
below were used in real sessions and changed what the agent produced — from
"here is example p = 13" to "here is why no example beyond p = 7 can tell us
anything new".

They are not magic phrases. They work because each one forces the agent off
its default path (the next example, the next test, the next audit) and onto a
mathematician's path (the next *question*).

Use them sparingly, at decision points. Do not paste all of them into every
prompt.

---

## 1. The five questions

**When:** the agent is about to compute another example, extend a table, or
"try p + 1".

```text
Stop. Before the next example: list the five questions a very strong
mathematician would need answered before touching another case of this
problem. For each, say what answering it would change about the main
statement. Then attack the highest-value question, not the next example.
```

What it does: converts "more data" into "which uncertainty matters". In
practice the agent's five questions usually include one that resolves the
problem structurally, and the example queue becomes irrelevant.

## 2. The Ramanujan noticing

**When:** a computation is large, or a proof is about to become a case
analysis.

```text
Give me the one-line observation that makes this computation unnecessary.
Answer first, derivation after. If no such observation exists, say so and
state what the smallest computation that could still change the answer is.
```

What it does: forces answer-first thinking. Many long enumerations in the
projects behind this repository were replaced by a single identity, a
monotonicity, or a parity argument that the agent could produce once asked
for it directly. The "derivation after" clause keeps the answer honest.

## 3. Pólya's four steps as the internal order

**When:** starting a pulse, or when a session is visibly looping.

```text
Work in Pólya's order and say which step you are on:
1. Understand: restate the object, quantifiers, and what exactly is unknown.
   Give the smallest non-trivial instance and the smallest degenerate one.
2. Plan: name the candidate routes (at most three) and the first decisive
   observation for each. Pick one and say why the others are worse.
3. Execute: carry out only that route, only as far as the decisive observation.
4. Look back: what changed in the judgment? What does not follow? What is
   the next single question?
```

Do **not** create files, agents, or gates per step. The four steps are a
thinking order, not a pipeline.

## 4. Descartes' rule: the smallest directly solvable unit

**When:** a problem is being split, or a route is being decomposed.

```text
Split the problem into the smallest units that can each be solved directly,
and stop splitting the moment a smaller unit would no longer change the route.
For each unit, state whether it is (a) a lemma to prove, (b) a counterexample
to construct, (c) a reduction to check, or (d) a decision that needs a human.
```

The stop clause is the point. The failure mode this counters is decomposition
into a parameter grid — mechanically small units that carry no decision.

## 5. Make the object explicit

**When:** the agent discusses an object by name or by property but has not
written it down.

```text
Write down the object explicitly: the defining equations, the group action
with its generators and their matrices, the coordinates, the base field and
characteristic. If any of these is undetermined, that is the first problem;
do not proceed until it is fixed.
```

Origin: a domain expert's remark that without the defining equations, nobody
could tell what was being blown up. A large fraction of apparent difficulty
in agent-run mathematics is an unspecified object.

## 6. Compress instead of enumerate

**When:** the agent has produced three or more examples along a parameter and
is about to produce a fourth.

```text
Bigger examples get less interesting. Either compute until you reach the
if-and-only-if condition, or find another way. State the general statement
the examples suggest, with quantifiers, and identify the single step whose
proof would make every further example redundant.
```

Origin: a domain expert's instruction, verbatim in spirit. It ended a
fifty-note example inflation in one message.

## 7. Attack the strongest form first

**When:** formulating a conjecture or checking a claimed theorem.

```text
State the strongest form of the claim you can. Then try to break it: smallest
cases, extreme cases, degenerate cases, hidden hypotheses, the case where
the parameter you have been holding fixed is allowed to vary. Report the
first thing that breaks and the corrected statement.
```

Finite evidence has a specific blind spot: it never tests the scale,
separation, or product families left free by the enumeration. Ask for those
explicitly.

## 8. Result-neutral framing

**When:** writing the goal for a session or a persistent objective.

```text
Rewrite this goal so that it is result-neutral: name the object, the
quantifiers, and the true boundary to be determined. It must be equally
satisfied by a proof, a structural counterexample, or a corrected boundary.
Remove any wording that presupposes the answer.
```

"Prove the conjecture" makes the agent hide counterexamples. "Determine the
sharp boundary" makes it report them.

## 9. Mathematical language only

**When:** a note or manuscript contains process vocabulary.

```text
Replace every process word with its mathematical content. "blocked" →
where exactly the proof is incomplete. "PASS" → what is proved under which
hypotheses. "finite-supported" → the exact range checked and what remains
open. "next task" → the remaining lemma or the object that would violate it.
Remove tool names, session names, and status labels from the mathematical
text.
```

A collaborator who is a mathematician should be able to read the note with no
knowledge that an agent existed.

## 10. Stop-condition check

**When:** the agent claims to be done, or a session has run long.

```text
Which of the stop conditions has been reached: proof, counterexample, strict
reduction, scoped route closure, or "no cheaper observation changes the
decision"? Quote the stop condition from the delegation. If none is reached,
name the single next observation and its cost. If one is reached, stop; do
not open an adjacent problem.
```

## 11. The cold audit (pointer)

The independent audit prompt is a full template:
[`../templates/audit-prompt.md`](../templates/audit-prompt.md). Its essential
instruction is "you have only the manuscript; break it".

---

## Anti-patterns in prompting

- **"Be rigorous."** Produces more words, not more rigour. Ask for the
  weakest step instead.
- **"Verify everything."** Produces a test harness around an unspecified
  object. Ask for the object first.
- **"Keep going until you find something historic."** Produced, in one
  project, a self-assessment against top journals within an hour and fifty
  working notes within a day. Ambition belongs in the long-term goal, not in
  the pulse prompt.
- **"Write a status update."** Produces a status page that is wrong within a
  day. Ask for the mathematical judgment that changed.
