---
title: "The Woodpecker Method: Can Repetition Actually Make Me Better at Chess?"
date: 2026-12-23
draft: true
---

*An ongoing experiment in tactical training, pattern recognition, and chess improvement.*

**Started:** 6 December 2026
**Last data update:** 22 December 2026
**Status:** Cycle 1 in progress

## Why I Started This Experiment

I've recently started playing chess again, and this time I want to approach improvement a little differently.

Like many amateur players, I've spent time solving tactical puzzles, playing games, and occasionally reviewing my mistakes. But I've often wondered how much of that practice translates into actual improvement.

Solving a puzzle is one thing. Recognising the same tactical idea during a game, with the clock ticking and no indication that a tactic exists, is something else entirely.

That's what interested me about the Woodpecker Method.

Rather than continuously solving new puzzles, the method focuses on repeatedly solving the same collection, ideally becoming faster and more accurate with each cycle. The idea is that repeated exposure might help tactical patterns become easier to recognise, leaving more time and attention for calculating variations and making decisions.

I decided to track the process rather than rely on a vague feeling that I'm improving. This article is the beginning of that experiment, not a success story written after the fact.

## My Training Plan

I'm working through an **Easy set of 222 puzzles**. The first cycle is deliberately manageable:

1. Solve **eight puzzles per day** until I finish the set.
2. Record the time taken, score, and any useful notes for each puzzle.
3. Take a **one- or two-day break** after completing the cycle.
4. Restart the same 222 puzzles, rather than moving on to a new set.
5. In later cycles, aim to increase the daily workload to **16 puzzles**, while watching for changes in accuracy and fatigue.

The tracker currently provides for seven cycles, although how far I get, and how the pace develops, will be part of the story.

I'm not treating speed as the only objective. A faster incorrect answer is not an improvement. Ideally, I want to see both more accurate solutions and less time spent identifying familiar patterns.

## What I'm Tracking

I built a small local tracking application that records each puzzle's position in the set, cycle, date, solve time, score, maximum possible points, and notes. It also stores Chess.com rating refreshes and game records.

The application exports a detailed JSON backup and an Excel spreadsheet for analysis. That gives me a way to compare cycles using the same measures, rather than changing the definition of progress halfway through.

For each completed cycle, I plan to review:

- **Completion:** start and finish dates, and number of puzzles solved.
- **Accuracy:** points earned as a proportion of available points.
- **Speed:** average, median, fastest, and slowest solve times.
- **Mistakes:** recurring errors, difficult themes, and patterns I failed to recognise.
- **Practical play:** Chess.com Rapid rating and performance in ten-minute and daily games.
- **Subjective observations:** whether positions feel more familiar, whether decisions become easier, and whether the increased workload causes fatigue.

The subjective notes matter, but I'll keep them separate from the measurable results.

## Baseline: The First 136 Puzzles

As of 22 December 2026, I'm still in my first cycle. Of the 222 planned puzzles, **136 have recorded completion data**, leaving 86 to go.

| Measure | Current result |
|---|---:|
| Cycle | 1 |
| Planned puzzles | 222 |
| Completed puzzles | 136 |
| Completion | 61.3% |
| Puzzle accuracy | 69.26% |
| Average solve time | 126.4 seconds |
| Median solve time | 106.5 seconds |
| Rapid rating on 6 December | 1,116 |
| Rapid rating on 22 December | 1,154 |
| Net rating change | +38 |

The difference between the average and median solve times suggests that some longer attempts are pulling up the average. That's one reason I want to track both measures: the average captures the overall time cost, while the median better represents a typical attempt.

An accuracy of 69.26% also leaves plenty of room for improvement. More importantly, it gives me a baseline against which to compare the same positions on later attempts.

At this stage, I cannot say whether the training is working. I haven't even completed the first pass, and there is no repeated-cycle data to compare yet.

## What About My Chess Rating?

My Chess.com Rapid rating was **1,116 on 6 December** and **1,154 on 22 December**, a net increase of **38 points** between those recorded refreshes.

That's encouraging, but it would be misleading to attribute the gain to the Woodpecker Method. Ratings fluctuate, and I'm also playing chess during this period. Opponent strength, game volume, ordinary variance, and other learning could all affect the result.

The rating is therefore a secondary outcome, not proof that the puzzle training caused an improvement.

The export also contains **397 ten-minute games from 2026**:

| Result | Games |
|---|---:|
| Wins | 187 |
| Losses | 176 |
| Draws | 34 |
| Total | 397 |

These games provide useful context, but the full-year totals should not be confused with performance *since the experiment began*. In later updates, I'll separate games played before and after 6 December, and compare similar periods where possible.

I also want to look beyond results. Am I overlooking fewer simple tactics? Am I recognising threats sooner? Am I making better decisions in positions that don't announce themselves as puzzles? Those questions are harder to quantify, but they are ultimately why I'm doing this.

## What I'm Noticing So Far

One useful part of recording individual attempts is that a wrong answer doesn't have to disappear into a percentage. I can return to the note and ask what actually went wrong.

For example, one early puzzle note says I was **searching for checkmate when the objective was to gain an advantage**. That's a more actionable observation than simply recording zero points. It suggests that I may sometimes narrow my search too quickly to a forcing finish, rather than evaluate the position and consider other tactical gains.

I don't yet know whether that is a recurring weakness or an isolated mistake. As the dataset grows, I want to group similar notes and see whether particular errors become less common after repeated exposure.

## The Questions I Want the Later Cycles to Answer

The most interesting part of the experiment will begin when I return to puzzles I've already solved.

### 1. Will I become more accurate?

I'll compare the proportion of available points earned in each cycle. Improvement would be encouraging, especially if it continues when the daily workload increases.

### 2. Will I become faster?

I'll compare average and median solve times across cycles, as well as the distribution of unusually slow attempts. I expect some improvement simply from remembering positions, so speed alone won't prove that my general tactical ability has improved.

### 3. Will I repeat the same mistakes?

If a puzzle I previously failed becomes easy, that may indicate useful learning. But I also want to know whether I genuinely recognise the tactical mechanism or merely remember the answer.

### 4. Will the higher daily pace help or hurt?

Moving from eight to sixteen puzzles a day should shorten the time needed for each pass, but it might also introduce fatigue. I'll watch for lower accuracy, rushed decisions, and longer sessions that become harder to sustain.

### 5. Will any of this transfer to actual games?

This is the big one. Repeated puzzles may improve performance on those exact puzzles without producing an equivalent change in unfamiliar game positions. I'll track Rapid rating, ten-minute game results, daily-game performance, and examples of tactical decisions from my games where I can identify them reliably.

Even if my rating rises, I won't automatically credit the training. And if my puzzle times improve while my game results remain flat, that will be worth reporting honestly too.

## How I'll Compare the Cycles

Once I have completed multiple passes, I'll add a table like this:

| Cycle | Dates | Puzzles | Accuracy | Average time | Median time | Rapid rating change |
|---|---|---:|---:|---:|---:|---:|
| 1 | In progress | 136/222 | 69.26% so far | 126.4 s | 106.5 s | +38 so far |
| 2 | Pending | | | | | |
| 3 | Pending | | | | | |
| 4 | Pending | | | | | |
| 5 | Pending | | | | | |
| 6 | Pending | | | | | |
| 7 | Pending | | | | | |

I'll update the first row with final cycle-one results rather than treating today's partial figures as the completed baseline. Later updates should also include examples of mistakes and difficult themes, not just charts with downward-sloping solve times.

## Where Things Stand

For now, the experiment is simple: **136 puzzles completed, 86 remaining in the first cycle, and a modest increase in Rapid rating during the same period**.

There is not enough evidence yet to claim that the Woodpecker Method is making me a stronger player. What I do have is a consistent training routine, a way to measure it, and a set of questions that future cycles can actually test.

I'm interested in whether the repeated exposure will make familiar tactical ideas quicker to spot, whether that improvement will survive a higher daily workload, and, most importantly, whether it will show up in real games.

I'll keep updating this article as the cycles progress, including the mistakes and disappointing results. If the method works for me, I want to be able to show how. If it doesn't, that's useful to know too.

---

*Data note: Figures reflect the tracking export through 22 December 2026. Cycle-one puzzle statistics are provisional. The 397 ten-minute games represent the available 2026 game collection, not exclusively games played during the training period.*
