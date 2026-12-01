# i-have-ocpd

**English** · [العربية](README.ar.md)

A Claude skill that makes every work decision deliberate. No choice is made by default, habit, or first idea. Each decision is examined by a panel of inner voices, has a stated reason, and the losing options are listed with why they lost.

> **About the name:** "I have OCPD" is a metaphor. It borrows the OCPD trap (deliberation that never ends and never ships) to describe what the skill guards against. The author does not have OCPD. Obsessive-compulsive personality disorder is a real clinical condition; this skill is not about it and is not meant to make light of it.

## How it works

0. **Weigh:** each decision gets a tier. Light (easy to undo, small effect) is decided inline in one line. Medium gets a simulated arena. Heavy (hard to undo, or architecture, data, interfaces, money, security) gets the full arena.
1. **Ask:** short multiple-choice questions, at most 2 batches. What is still open becomes a labeled assumption.
2. **Research:** find the real options. Nothing invented; unknowns are marked "unspecified".
3. **Frame:** a decision brief with the question, 2 to 4 options, facts, assumptions, constraints, and success criteria.
4. **Arena:** independent subagents judge the brief.
5. **Decide:** the Decider picks one option.
6. **Gate:** the Sage approves the decision, sends it back with a specific gap, or stops over-analysis.
7. **Present:** you see the decision, its reason, the rejected options, the strongest standing objection, and the Sage's verdict.

## The voices

| Voice | Model | Job |
|---|---|---|
| Perfectionist | sonnet | Pushes for the highest-quality option |
| Skeptic | sonnet | Attacks every option: failure modes, edge cases, wrong assumptions |
| Rule-Keeper | sonnet | Consistency with standards and earlier decisions |
| Architect | sonnet | Structure, coupling, maintainability, scale |
| Resource-Guard | sonnet | Cost, time, effort: is it worth it? |
| Gap-Finder | sonnet | What is missing: options, requirements, questions, facts |
| Decider | opus | Chooses, gives the reason, names the standing objection |
| Sage | opus | Final gate. Can stop deliberation that adds nothing |

The Sage exists because of the OCPD trap itself: endless deliberation that never ships.

## Install

**Claude Code:** copy the skill folder into your skills directory.

```bash
git clone https://github.com/ali4o/i-have-ocpd
cp -R i-have-ocpd/skills/i-have-ocpd ~/.claude/skills/        # all projects
# or
cp -R i-have-ocpd/skills/i-have-ocpd .claude/skills/          # this project only
```

**Claude apps (web, desktop):** zip the `skills/i-have-ocpd` folder and upload it as a custom skill.

The skill turns on by itself during planning, architecture, building, design, code, documents, and reviews. It stays off in casual chat and learning sessions.

## Before you use it

- **Cost:** only heavy decisions launch real subagents: 8 calls per decision in the usual case (6 Sonnet, 2 Opus). With every optional step (an added option, a rebuttal round, two send-backs) the worst case is about 35. Light and medium decisions launch none. If a task has more than 5 heavy decisions, the skill asks before running them all.
- **Decision log:** the skill keeps a log of every decision (default `DECISIONS.md` at the project root, after asking where) and passes it to the voices, so they can check consistency with earlier choices.
- **The Sage is not an outside judge:** it runs on the same model family as the Decider, so it can share its blind spots. It must name the weakest point of the decision before giving its verdict.
- **Needs a subagent tool:** without one, the skill runs a simulated arena inside a single model and says so. The voices are less independent that way.

## License

[MIT](LICENSE)
