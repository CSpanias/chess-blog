---
title: "The Woodpecker Method: Can Repetition Actually Make Me Better at Chess?"
date: 2026-12-23
draft: true
---

*An ongoing experiment in tactical training, pattern recognition, and chess improvement.*

**Started:** 6 December 2026
**Last data update:** 22 December 2026
**Status:** Cycle 1 in progress


# Who Am I?

TL;DR: An average Joe.

Like many people out there, I've been playing chess on and off for years. I started playing over the board (OTB) with friends as a kid, then got drawn into competitive esports ([Dota](https://liquipedia.net/dota2/Version_5.84c) and then [Dota 2](https://www.dota2.com/home)). I've been a [Chess.com](https://www.chess.com/) member since 2018, mostly playing daily and rapid games.

There have been periods when I actively tried to improve, mainly by reading books, but my rating has always fluctuated somewhere between 1100 and 1200. Eight years of playing (mostly) the London System on repeat yielded little progress; who would have guessed!

# Why I Started This Experiment

I've recently started playing chess more actively again, and this time I wanted to approach the game a little differently and see if I could actually get better at it. While I was researching different training methods, I came across [The Woodpecker Method](https://www.amazon.co.uk/dp/1784832774).

In brief, the method involves repeatedly solving the same set of tactical puzzles rather than continuously tackling new ones (as I did in the past). The idea is that repeated exposure reinforces pattern recognition and improves calculation speed, ideally making you faster and more accurate with each cycle.

I'm 37, work full-time (which also involves a fair amount of studying), and have limited time for chess. With that in mind, I came up with a manageable plan which brings us to the next section.

# My Training Plan

I'm working through the "easy" set of 222 puzzles. The plan is as follows:

1. Solve **eight puzzles per day** until I finish the set.
2. Record the time taken, score, and any useful notes for each puzzle.
3. Take a short break after completing the cycle.
4. Start the next cycle using the same set, aiming to double the number of puzzles solved per day (e.g., from eight to sixteen in the second cycle).
5. Repeat this process for each subsequent cycle until all puzzles can be solved in a single day or until I reach the planned seven cycles.

Some additional notes that might be worth noting as potential confounding variables:

- My main goal was to improve accuracy first, then speed. After all, a faster incorrect answer isn't really an improvement, is it? For this reason, I had imposed a time-limit of two minutes per puzzle.
- I also planned to supplement my training by reading [The Amateur's Mind](https://www.amazon.co.uk/Amateurs-Mind-Turning-Misconceptions-Mastery/dp/1890085022) by Jeremy Silman whenever I had some extra time or energy, particularly over the weekends.
- Over that time, I continued to play daily and rapid games online as normal.

# What I'm Tracking and How

Since I exclusively play online (unfortunately, there aren't many chess clubs near me), I decided against setting up the positions on a physical board. Instead, I used [Chessvision.ai](https://chessvision.ai/) to create a private collection of all 222 puzzles on Chess.com. To simplify my tracking, I built a small local application, [Woodpecker Tracker](https://github.com/CSpanias/woodpecker-tracker), to record my training sessions and track my progress over time.

Each day, typically during my lunch break at work, I'd open my laptop, grab the book to check the solutions, log in to Chess.com, launch Woodpecker Tracker, and start solving puzzles.

The application records each attempt, including how long it took, whether I solved it correctly, and any mistakes worth revisiting. In addition, it tracks my Chess.com rating and game history, allowing me to compare puzzle performance with my results in actual games. All this information was exported for analysis and formed the basis of this article.

This allowed me to evaluate my progress using actual data rather than relying solely on how much I felt I'd improved.

# Baseline: My First Cycle

## WoodPecker Puzzles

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

## Chess Rating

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

## Observations So Far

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
