# Project layout

Directories exist only when needed. A project with one mathematical unit
omits `units/`.

```text
math-project/
├── AGENTS.md                         # stable boundaries for agents (templates/agent-instructions.md)
├── README.md                         # object, quantifiers, scope, authoritative entry point; no status
├── .gitignore                        # scratch/, LaTeX build products, environments
├── SPEC.md                           # only while a long autonomous run is live; discarded when it ends
├── notes/
│   ├── 000-cutover-YYYY-MM-DD.md     # only when onboarding an existing project
│   ├── 001-exact-formulation.md
│   ├── 002-counterexample-to-strong-form.md
│   ├── 003-corrected-conjecture.md
│   ├── 004-reduction-to-key-lemma.md
│   └── 012-manuscript-<working-title>.md
├── computations/                     # only when a computation bears weight
│   └── <theorem-name>/
│       ├── driver.py                   # parameterised by mechanism, not by p
│       ├── README.md                   # entry point, versions, scope, reproduction command
│       └── output/                     # raw output frozen at promotion
├── papers/                           # only after a manuscript note exists
│   └── <actual-paper-title>/
│       ├── <actual-paper-title>.tex    # comment: origin manuscript note
│       └── references.bib
├── releases/                         # top level, at the unit root; only snapshots actually sent
│   └── <date-event>/
│       ├── release.md                  # date, target, source paper, superseded release
│       └── <files actually sent>
└── scratch/                          # gitignored; may be empty or deleted
```

`SPEC.md` is run-scoped, not permanent. It is frozen at the unit root
before a long autonomous run (method §10), read by the running session,
and discarded when the run ends. The terminal outcome is recorded in a
result note or the manuscript appendix, never by keeping the spec.

Multiple units:

```text
math-project/
├── README.md                         # stable map of units only
└── units/
    ├── <unit-a>/                     # each unit: its own AGENTS.md, notes/, computations/, papers/, releases/, scratch/
    └── <unit-b>/
```

Directions that do not share an object, quantifiers, a load-bearing
result chain, or an active paper are different units.

## What each file may contain

| File | May contain | Must not contain |
|---|---|---|
| `README.md` | object, quantifiers, scope, entry point (paper or terminal note), unit index | current obstacle, next step, run status, progress |
| `AGENTS.md` | stable working boundaries | mathematical progress |
| `SPEC.md` | main statement with quantifiers, at most three routes with go/no-go criteria, budget, exclusions | results, progress, anything after the run ends (it is discarded) |
| `notes/NNN-*.md` | precise statement, argument, what follows and what does not, links to upstream notes | process language, tool names, status labels |
| `notes/000-cutover-*.md` | what was seen on cutover day; established / refuted / unverified claims with sources | rolling next steps, task lists, future state |
| manuscript note | paper-shaped synthesis linking every upstream note used | anything not traceable to a note |
| `papers/<title>/` | the authoritative text, a back-link to its origin manuscript note | a second, diverging copy of proofs |
| `releases/<date-event>/` | files actually sent, one-page `release.md` | packages prepared but not sent; hashes and manifests |
| `computations/<theorem>/` | one driver, README with versions and scope, raw output frozen at promotion | per-parameter scripts, exploratory runs |
| `scratch/` | anything | anything that a note or paper depends on |

## Naming

Note file names describe mathematical content:
`counterexample-to-uniform-bound`, `corrected-conjecture`,
`reduction-to-compactness-lemma`, `proof-of-local-lemma`. Not `task-003`,
`gate-result`, `claim-status`, `review-pass`.

Paper directories use the actual working title. Release directories use
the date and event: `2026-09-07-arxiv-v1`, `2026-10-02-sent-to-expert`.

## Versioning

Git holds ordinary history. No `v2-final-final` file names, no internal
`archive/` copies, no snapshots for internal rewrites. Commit when a
mathematical result, a reusable fix, or a reproducible entry point
appears; not for process state.

Environment versions (Python, Sage, Singular, Macaulay2, Lean, …) go in
the computation README. Environments, caches, and large raw outputs stay
out of Git.
