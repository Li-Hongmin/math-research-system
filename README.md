# math-research-system

An operating method for running AI coding agents (Codex, Claude Code, or similar)
on research-level mathematics.

This is not a framework, a harness, or a library. It is a small set of documents
and drop-in templates that encode what worked, and what failed, over several
months of using agents on open problems in pure mathematics. One of those
projects — a positive-characteristic quotient-singularity project — produced
[arXiv:2609.07182](https://arxiv.org/abs/2609.07182); the story of how is in
[`docs/case-study.md`](docs/case-study.md).

Everything here is a **candidate method**. It comes from retrospective
observation of a handful of projects run by one person, not from controlled
comparison. Treat it as a starting point that you will edit.

## The problem this solves

Agents are good at producing *activity*: notes, scripts, examples, test
harnesses, status pages, audit reports. Mathematics does not advance by
activity. It advances when a judgment changes: a conjecture is refuted, a
proof gap is located, a route is closed, a general statement replaces a pile
of cases.

A general-purpose "scientific" agent setup — evidence ledgers, gates, constant
self-auditing — turned out to be actively harmful on mathematics. It built
elaborate verification around objects that had never been constructed
explicitly, and it never wrote examples up clearly enough for a human
mathematician to read. Mathematics needs a different, and lighter, pipeline.

## The method in one page

1. **Two layers.** A small permanent *mathematical layer* (numbered result
   notes, theorems, counterexamples, parameterised computations that bear
   weight, manuscripts) and a disposable *execution layer* (`scratch/`,
   gitignored). Only things that change a mathematical judgment or support a
   public deliverable go in the permanent layer.

2. **Three questions before any action.**
   - Which mathematical judgment will this change?
   - Which outcomes would make the next step different?
   - What is the cheapest direct observation that distinguishes them?

   If no outcome changes what you would do next, do not run it.

3. **Result-neutral goals.** Long-term goals name an object, quantifiers, and
   the true boundary to be determined — never "prove the conjecture". Each
   work pulse decides exactly one finite proposition and has a stop condition
   (proof, counterexample, strict reduction, scoped route closure, or "no
   cheaper discriminating observation exists").

4. **Think like a mathematician, on purpose.** Ask the agent for the five
   questions a strong mathematician would need answered before touching the
   next example. Ask for the one-line "noticing" that makes a computation
   unnecessary. Use Pólya's four steps and Descartes' rule of splitting into
   the smallest directly solvable unit. These are prompt patterns, and they
   measurably changed output quality. See [`docs/prompts.md`](docs/prompts.md).

5. **The expert chooses the question and the object.** The most valuable human
   input was never grading agent output. It was one paragraph saying *this* is
   the object, or *stop enumerating, compress*. Design the loop so that a
   domain expert's few minutes land on route choice, not on proofreading.

6. **Independent audit.** Before anything leaves the project, a separate agent
   session, given only the manuscript and told to break it, reads it cold. It
   catches what the generating session cannot see.

7. **Humans hold the gates.** Publishing, sending to collaborators, submitting,
   and stating priority are human decisions. The paper carries an AI-use
   disclosure.

8. **Do not build the scaffolding.** No `proofs/` directory, no claim ledger,
   no evidence folder, no `NOW.md`, no status page, no backlog, no run
   manifests, no audit reports. Proofs live in notes and papers. Git holds
   history.

## Quick start

```text
my-problem/
├── AGENTS.md                # copy from templates/agent-instructions.md
├── README.md                # what the object is, what is settled, entry point
├── notes/
│   └── 001-<exact-formulation>.md
├── computations/            # only when a computation bears weight
├── papers/                  # only after a manuscript note exists
└── scratch/                 # gitignored
```

1. Copy [`templates/agent-instructions.md`](templates/agent-instructions.md)
   to `AGENTS.md` (or `CLAUDE.md`) in a new directory and fill in the object, quantifiers, and the result-neutral goal.
2. Write `notes/001-*.md` yourself, or with the agent: the exact statement,
   the smallest examples you already understand, and the first thing you do
   not know. Use [`templates/result-note.md`](templates/result-note.md).
3. Start a session. Give it one finite proposition and a stop condition
   (there is a delegation template in `docs/method.md`).
4. When a note claims a theorem, open a fresh session with
   [`templates/audit-prompt.md`](templates/audit-prompt.md).
5. When a story is complete, write a manuscript note, then promote it to
   `papers/<title>/`. You decide when it leaves the repository.

For literature, use the companion tool
[Corpus Atlas](https://github.com/Li-Hongmin/corpus-atlas) to build a frontier
map before committing to a route and to check novelty before promoting a
manuscript. Write the problem down independently *first*, then search, so the
literature does not anchor you.

## Contents

| Path | What it is |
|---|---|
| [`docs/method.md`](docs/method.md) | The operating method: layers, pulses, goals, notes, promotion, computation, multi-agent boundaries |
| [`docs/prompts.md`](docs/prompts.md) | Mathematician-style prompt patterns with concrete templates |
| [`docs/failure-modes.md`](docs/failure-modes.md) | Named failure modes and the cheapest counter to each |
| [`docs/case-study.md`](docs/case-study.md) | How one project went from an agent's sprawl to a submitted paper |
| [`templates/agent-instructions.md`](templates/agent-instructions.md) | Drop-in agent instructions (copy to `AGENTS.md` / `CLAUDE.md`) |
| [`templates/project-layout.md`](templates/project-layout.md) | Directory layout and what each directory is allowed to hold |
| [`templates/result-note.md`](templates/result-note.md) | Skeleton for a numbered result note |
| [`templates/audit-prompt.md`](templates/audit-prompt.md) | Cold-read audit prompt for an independent session |

## What this is not

- Not a claim that agents can do research mathematics unsupervised. In the
  cases behind this repository, every published result had a human
  mathematician choosing the question and checking the argument.
- Not a benchmark or an evaluation protocol. Comparing methods is a separate
  experiment with its own design; do not mix it into daily research.
- Not tied to one vendor. The patterns were used with several agent products
  and are written to be portable.

## Contributing

Issues and pull requests that add a *named failure mode with a concrete
counter*, or a prompt pattern that changed an outcome in a real project, are
welcome. Please do not add scaffolding (dashboards, ledgers, state files); the
method's main claim is that these cost more than they return in mathematics.

## License

MIT. See [`LICENSE`](LICENSE).
