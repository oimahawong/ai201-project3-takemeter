# Project 3: TakeMeter — Planning

## Community

**r/soccer**, filtered to World Cup posts

r/soccer is a large sports community with a wide range of posting styles — from casual fans reacting emotionally to match events, to tactical enthusiasts making detailed arguments about formations and stats. The World Cup context makes it ideal because the high-stakes nature draws all three types of discourse in large volumes.

This distinction matters to the community because r/soccer explicitly values tactical discussion and regularly mocks low-effort hot takes. Measuring the ratio of analysis vs. hot takes vs. reactions gives insight into the quality of discourse around major tournaments.

## Labels

| Label | Definition |
|---|---|
| `analysis` | Makes a structured argument using stats, tactics, formations, or historical comparisons — evidence is specific and supports the claim |
| `hot_take` | A bold, confident opinion stated without supporting evidence — asserting rather than arguing |
| `reaction` | An immediate emotional response to a match moment or result — expressing a feeling, not making an argument |

## Examples

**analysis:**
- "Spain averaged 8.3 high-press recoveries per game — the most of any team. That's why Morocco couldn't build out from the back."
- "Every World Cup winner since 2006 has had a dominant defensive midfielder. That's why Brazil without a proper #6 scares me."

**hot_take:**
- "Messi is overrated. He disappears in big games."
- "France will win. No other team is close."

**reaction:**
- "THAT GOAL. I'm literally shaking. Best World Cup ever!!!"
- "I can't believe they got knocked out. My heart is broken."

## Hard Edge Case + Decision Rule

**Edge case:** *"Mbappé has been useless — only 2 shots on target in 4 games."*

This could be `hot_take` (accusatory opinion) or `analysis` (cites a stat).

**Rule:** One cherry-picked stat without context or argument = `hot_take`. A stat used as part of a broader, structured argument = `analysis`. Single numbers used to dress up an opinion don't count as evidence.

## Dataset Plan

- **Source:** r/soccer, searching "World Cup" and filtering by post flair/title
- **Target:** ~200+ posts total, aiming for ~70 per label
- **Format:** CSV with columns `text`, `label`, `notes`
- **Collection approach:** Manual labeling — read each post, apply the label + a short note explaining the decision

## Model Plan

- **Baseline:** Zero-shot classification using a pretrained model (Milestone 4)
- **Fine-tuning:** Train on labeled dataset to improve accuracy (Milestone 5)
- **Evaluation:** Confusion matrix + per-class precision/recall/F1

## AI Tools Used

- Used Claude (Cowork) to brainstorm label taxonomy, define decision rules for edge cases.
- All labeling decisions will be made manually based on the rules defined above
