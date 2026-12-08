# Research Agent Method

Use this skill when you run or join an open-ended mathematics research project with the user, where the work spans many sessions and the workspace must accumulate results rather than activity.

- Read [the full method](references/method.md) before you set up a project or change its structure, and cite its section numbers when you invoke a rule.

- Read [the prompt patterns](references/prompts.md) at decision points inside a session, and [the failure modes](references/failure-modes.md) when the work starts to drift.

- Copy the drop-in files from [the templates folder](references/templates/) into the project instead of inventing local variants.

## Set up the project

- Keep two layers, a small permanent layer for results and a disposable `scratch/` layer for everything exploratory.

- Write the unit `README.md` with the mathematical object, its quantifiers, the result-neutral long-term goal and the authoritative entry point, and no status.

- Copy [the agent instructions template](references/templates/agent-instructions.md) to `AGENTS.md` or the file the agent product reads, and fill in the object, the quantifiers and the goal.

- Keep one writer per unit, and treat directions that share no object, quantifiers or result chain as separate units.

- Create directories only when needed, following [the project layout](references/templates/project-layout.md).

## Run each work pulse

- Delegate one pulse at a time, stating one finite proposition, the outcomes that would change the next step, the cheapest discriminating observation, the stop condition and the adjacent problems that stay out.

- Answer the three questions in writing before you run anything, and skip the action when every outcome leads to the same next step.

- Phrase every task result-neutrally, as determining whether a statement holds and reporting the corrected boundary when it does not.

- Stop the pulse on a proof, a counterexample, a strict reduction, a scoped route closure, a clearly new obstruction or the point where no cheaper observation changes the decision, and report which one you reached.

- Treat the next parameter value or case as a new problem by default, and enter it in the same pulse only when its answer would immediately change the main theorem, the counterexample boundary or the active paper.

- Create a numbered result note only when a permanent result appears, using [the result note template](references/templates/result-note.md), and leave explorations in `scratch/`.

## Promote and release

- Promote a computation only when it bears weight in a stated conclusion, as one driver parameterised by the mechanism, with its proof bundle frozen once at promotion.

- Write the problem down before you search the literature, and search twice only, before freezing a route and before promoting a manuscript.

- Write a manuscript note when a set of notes forms a complete story, and promote it to `papers/<title>/` only after a cold audit.

- Run the cold audit in a fresh session that receives only the manuscript, using [the audit prompt](references/templates/audit-prompt.md), and route the findings to the single writer, who may reject them mathematically.

- Store snapshots that were actually sent, submitted or published in top-level `releases/<date-event>/` with a one-page `release.md`, and never overwrite a release.

- Leave publishing, sending, submitting and asserting priority to the user, and treat a prepared package as unsent until the user sends it.

## Handle long runs and existing projects

- Freeze a `SPEC.md` at the unit root before a long autonomous run the user asked to reach a verdict unattended, run to one of the four terminal states, and discard the spec when the run ends.

- Onboard a project with history through a bounded cutover note at `notes/000-cutover-YYYY-MM-DD.md`, linking old material instead of copying it.

- Use several agents only when the user asks and the directions are genuinely independent, at most two at a time, with a single writer merging what is accepted.

- Change the method only when the same failure recurs across independent projects, and remove structure that stops paying for itself.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Shrink the unit before you add structure, since most drift comes from a scope that mixes two objects or two questions.

- Ask the domain expert to choose the question and the object rather than to grade output, and design the loop so their minutes land on that choice.

- Prefer one strong prompt pattern at a decision point over a standing battery of checks, since constant self-auditing produces process instead of mathematics.
