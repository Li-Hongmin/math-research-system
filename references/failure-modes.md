# Failure modes

Each entry names a pattern, what it looks like from the outside, and the
cheapest counter. The counters are all in [`method.md`](method.md) or
[`prompts.md`](prompts.md); this file is the index by symptom.

## 1. Example inflation

**Looks like:** working notes multiply, each computing the next case
along a parameter. Every note is individually correct. None changes
the statement.

**Why it happens:** the next example is always the cheapest available
action, and agents default to the cheapest available action. Nothing in
the loop asks whether the example would change anything.

**Counter:** the three questions (method §2). Adjacent parameters are
new problems by default (method §4). The "compress instead of enumerate"
prompt (prompts §6). The instruction itself — bigger examples get less
interesting, compute to the iff or find another way — is the counter,
because it removes the default action.

## 2. Renaming and repackaging that looks like progress

**Looks like:** the same lemma appears as a "theorem package", then a
"frontier note", then a "route decision", then a "manuscript core", with
increasingly formal metadata and no new mathematics. Directory
reorganisations happen weekly.

**Why it happens:** packaging produces visible artefacts with no risk of
being wrong. It is rewarded by any metric that counts files.

**Counter:** notes are created only on a permanent mathematical result
(method §5). Physical reorganisation happens at most once per phase
(method §6). Tidying does not count as progress (method §13).

## 3. Premature journal-tier self-assessment

**Looks like:** at the moment a topic is chosen, the agent produces a
table placing the future paper at a top-tier journal. Later, the same
agent grades the same work lower.

**Why it happens:** the user asked for something ambitious, and the agent
optimised the stated ambition rather than the mathematics.

**Counter:** the agent does not grade its own results against journals
(method §10). Ambition lives in the result-neutral long-term goal, not
in the pulse prompt (prompts, anti-patterns).

## 4. "Ready for external review" as a terminal state

**Looks like:** anonymised packet prepared, referee instructions
written, hashes recorded, status set to `READY_FOR_EXTERNAL_REVIEW`.
Nobody sends it. Finished manuscripts sit in this state.

**Why it happens:** the preparation is agent work; the sending is a
human gate. The agent's loop ends at the gate and nothing pulls the
human through it.

**Counter:** a prepared package is not "sent" (method §11). The state
is a *transition*, and an unsent manuscript left waiting for weeks is a
decision the human owes, not a backlog item. The cheapest way through
the gate is to send it to one domain expert with a two-line question.

## 5. Stop rules written but never executed

**Looks like:** a contract with a deadline and resource percentages; a
research programme with an admission rule and a budget table. The
deadline passes with no action. The budget table is annotated
"historical" the day it is written.

**Why it happens:** the stop rule is stored in a document, not in the
loop. No session reads it at the moment the decision is due.

**Counter:** stop conditions live in the *delegation* of the current
pulse (method §3), where the session that must obey them will read them.
A stop rule is executed when it is attached to a specific route with a
specific observation, inside the delegation that starts the work.

## 6. Over-engineered verification around an unconstructed object

**Looks like:** governance scripts, defect vectors, dependency
declarations, multi-round blind review — applied to a variety that has
never been written down with its defining equations. Verification
passes. A mathematician cannot tell what is being claimed.

**Why it happens:** a general "scientific evidence" setup transfers
badly to mathematics. It checks process. Mathematics needs the object
first.

**Counter:** make the object explicit (prompts §5). No `proofs/`,
ledgers, or evidence folders (method §1). Rigour is expressed in
mathematical sentences, not in evidence grades (method §5).

## 7. Finite evidence promoted to a general claim

**Looks like:** a finite check is stated, one step later, as a
theorem. Or a candidate inequality holds on every row of a large table
and fails on an infinite family whose free parameter the table never
varied.

**Why it happens:** enumeration cannot test the scales, separations, or
product families it holds fixed.

**Counter:** a general conclusion needs an analytic finitisation, a
complete structural classification, or a checkable exhaustive
certificate (method §7). Before investing in a proof of an inequality
inferred from finite data, test the families the data left free (prompts
§7).

## 8. Mutable state pages

**Looks like:** `NOW.md`, `state.yaml`, a current-position page. During
a fast week it silently drops an unresolved range and claims a phase is
closed. The error is found only by recomputing set differences from the
stable notes.

**Why it happens:** any state that must be manually synchronised with
the mathematics will drift; the mathematics moves faster than the sync.

**Counter:** no status pages. Recover state from the frozen cutover
note, the few latest load-bearing notes, and their links (method §1,
§6).

## 9. Persistent goals outliving their unit

**Looks like:** a persistent objective set for one sub-problem keeps
firing after the work has moved to a different object, and injects
results from the old unit into the new context.

**Counter:** goals are per unit and result-neutral; the pulse question
exists only in the delegation and is gone when the pulse ends (method
§3). When resuming, only the unit README, the directly relevant notes
and the user's latest instruction are authoritative, so a stale session
goal has no standing (method §4). Archive sessions that carry stale
goals instead of reusing them.

## 10. Self-audit loops

**Looks like:** the generating session reviews its own proof several
times over, each round finding cosmetic issues and adding confidence
language.

**Why it happens:** the session shares the blind spots of its own
derivation.

**Counter:** independent cold audit in a fresh session with only the
manuscript (method §9, audit template). After two same-source rounds the
marginal value is zero; stop.

## 11. Invisible production

**Looks like:** a parallel agent delivers several milestone archives in
one day. The local repository has no record of any derivation; a later
self-correction — a family of conclusions withdrawn because an objective
was minimised with the wrong sign — can only be reconstructed from
output files.

**Counter:** a single writer per unit; agents deliver mathematical
statements with their weakest step named, not archives (method §12).
Objective function, normalisation, and sign conventions get an
independent checker *before* a result built on them is accepted.

## 12. Literature as narrative support

**Looks like:** a search finds a stronger prior theorem; the
manuscript's claim is quietly softened so the "breakthrough" framing
survives.

**Counter:** cite precisely and keep only the genuinely new part
(method §8). Write the problem independently before searching so the
search can change the judgment rather than decorate it.
