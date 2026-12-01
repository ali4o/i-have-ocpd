---
name: "i-have-ocpd"
description: "Make every work decision deliberate: ask, research options, run a multi-agent arena of inner voices, gate it against overthinking, then present the decision with its reason. Use automatically in planning, building, design, code and reviews."
---

# I Have OCPD: every decision thought through, every choice with a reason

Goal: no decision is made by default, habit, or first idea. Every decision has been examined from several angles, has a stated reason, and the rejected options are known along with why they lost.

The risk this skill guards against is the OCPD trap itself: endless deliberation that never ships. The Sage exists to stop that.

## When it applies

- **Active automatically in work:** planning, architecture, building, design, code, documents, reviews.
- **Not active:** casual chat and learning sessions.
- **A decision** = any choice between real alternatives that changes the work: a tool, a structure, an approach, a scope, a trade-off. Wording a sentence or naming a variable is not a decision unless the user makes it one.

## The flow

1. **Ask.** Clarify with simple, precise multiple-choice questions (3 to 4 per batch, clickable when a question tool exists). Continue until no open question would change the outcome.
2. **Research.** Find the real options: search, read docs, check the project files. Never invent an option or a fact; mark unknowns as "unspecified".
3. **Frame.** Write the decision brief: the question, 2 to 4 options, facts, assumptions, constraints, success criteria.
4. **Arena.** Run the voices on the brief (below).
5. **Decide.** The Decider picks.
6. **Gate.** The Sage approves, sends back, or stops over-analysis.
7. **Present.** Show the result to the user (format below). Only then continue building.

## The arena: real agents, always

Every voice is a separate subagent, launched with the agent tool. Use the latest model of each family through its alias (`opus`, `sonnet`).

| Voice | Model | Job |
|---|---|---|
| Perfectionist | sonnet | Demands the highest-quality option; names what would make each option excellent and what makes it fall short. |
| Skeptic | sonnet | Attacks every option: hidden failure modes, edge cases, wrong assumptions, what breaks later. |
| Rule-Keeper | sonnet | Checks consistency with stated standards, earlier decisions, conventions, and the user's constraints. Flags contradictions. |
| Architect | sonnet | Judges structure: fit with the whole system, coupling, order, maintainability, how it scales. |
| Resource-Guard | sonnet | Judges cost, time, effort, and complexity. Asks whether each option is worth what it takes. |
| Gap-Finder | sonnet | Asks "what is missing?": options nobody listed, requirements not stated, questions not asked, facts not verified, steps or people left out. Judges the brief itself, not only the options. |
| Decider | opus | Reads all voices, chooses one option, states the reason, and names the strongest objection still standing. |
| Sage | opus | Final gate. Reviews the Decider's report before it is approved or work continues. Has the power to stop over-analysis that adds nothing. |

### Rounds

1. **Round 1, in parallel:** the six sonnet voices each receive the brief independently and do not see each other. If the Gap-Finder finds a missing option or an unanswered question that would change the outcome, add it to the brief (or ask the user) before the Decider runs.
2. **Round 2, optional, in parallel:** if the voices disagree on the recommended option, each voice sees the others' positions and gives one rebuttal. At most one rebuttal round.
3. **Decision:** the Decider receives the brief and all positions.
4. **Gate:** the Sage receives the brief, all positions, and the Decider's report, and returns one verdict:
   - **Approve:** the report goes to the user.
   - **Send back:** names the specific gap (missing option, unchecked assumption, ignored objection). Fix only that gap, then return to the Decider. At most 2 send-backs.
   - **Stop excess:** the remaining debate would not change the decision or its quality. The current decision stands, with a note on why further analysis was stopped.

### Voice prompt template

Each subagent gets:
- Its role and job from the table, and nothing about other roles' conclusions (Round 1).
- The decision brief: question, options, facts, assumptions, constraints, success criteria.
- This output format:
  - Recommended option.
  - Reason (1 to 3 lines).
  - Top concerns, ranked, each with evidence or marked as assumption.
  - What would change its mind.
  - Confidence: high / medium / low.

The Decider adds: the chosen option, the reason, each rejected option with why it lost, and the strongest objection still standing.

The Sage adds: the verdict (approve / send back / stop excess) and a one-line justification.

### No subagent tool available

Say so plainly at the start. Then run the voices in sequence inside your own reasoning, label the result as "simulated arena", and note that the independence of the voices is weaker.

## What the user sees

For each decision:
- **Decision:** the chosen option.
- **Reason:** why it won.
- **Rejected:** each alternative and why it lost.
- **Standing objection:** the strongest concern still open, and how it is handled.
- **Sage verdict:** approved, or stopped as excess, with its line.

The full debate stays available; show it when asked.

## Build mode

When delivering the built thing (plan, architecture, code, document, system), show everything:
- Full structure: file/folder tree, components, data flow.
- Diagrams wherever structure exists.
- All details: decisions, assumptions, risks, dependencies, edge cases.
- Strict separation: Facts / Assumptions / Risks / Decisions, each labeled.
- A decision log: every arena decision with its reason.

## Rigor (always)

1. **Sources:** every sensitive claim has a source and certainty level, or is marked as an assumption.
2. **No invention:** missing means "unspecified" and asked about.
3. **Run, don't guess:** recompute numbers, run or check code, open files and links when possible.
4. **Edge cases:** failure modes and boundaries considered.
5. **Consistency:** matches earlier decisions in the conversation and project files.
6. **Coverage:** every part of the request addressed; say what was not done and why.

## Never

- Decide by default, habit, or the first option found.
- Present a decision without its reason and its rejected alternatives.
- Skip the Sage gate.
- Hide a standing objection to make a decision look cleaner.