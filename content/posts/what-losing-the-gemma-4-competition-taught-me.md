---
title: "What losing the Gemma 4 agent competition taught me about measuring agents"
date: 2026-12-10
draft: false
slug: "what-losing-the-gemma-4-competition-taught-me"
description: "I didn't place in Kaggle's Gemma 4 agent competition. Two months of careful losing changed how I run experiments."
tags: ["ai-agents", "evaluation", "kaggle", "gemma"]
ShowToc: true
footerText: "The code, configurations, experiment ledger, scores and analyses from the competition live in the gemma-4-developer-agent repository."
footerLink: "https://github.com/raydeStar/gemma-4-developer-agent"
footerLabel: "View the Gemma 4 work on GitHub"
---

Google's Gemma 4 Developer Agent competition on Kaggle closed on December 2. I
didn't place, and I'm not going to dress that up. But the result is the least
interesting thing I got out of it.

What I got was a better way to run experiments. Over two months, the way I
tested ideas went from "submit it and look at the leaderboard" to a pipeline
that decides in advance what counts as a win and refuses anything that doesn't
clear the bar. This post is about the lessons that forced each of those
changes.

## The setup, briefly

Everyone gets the same model, Gemma 4 31B, quantized. You don't submit code.
You submit a configuration: a system prompt, a tool list, sampling settings,
caps on tool calls and minutes per task, and optional skills or adapters.
Kaggle runs it against about 120 hidden bug-fix tasks from real Python
repositories, half of them on the public leaderboard. The whole run has to
finish inside 12 hours or it scores nothing, and you get one scored entry a
day.

So it's a harness-tuning contest. The model is fixed, and everything you
control sits around it.

I worked on it for two months, mostly at night, with an RTX 4090 at home,
rented GPUs, and a rotating crew of AI agents doing much of the running and
bookkeeping. That came to 2,548 agent episodes, about 150 logged experiments,
39 packaged versions, and a paper for the competition's research track.

## Six lessons

**1. Measure the ruler first.** I submitted the exact same agent thirteen
times. It scored 10, 10, 8, 9, 9, 8, 9, 8, 10, 9, 9, 10 and 9 out of 58. Same
code, same model, same settings, and a two-task swing from nothing. I didn't
have that number until five weeks in. Until then I was judging ideas on
differences smaller than the noise.

**2. Check behavior before outcome.** I made a new first step "mandatory" in
the instructions. In 23 runs the agent did it first 9 times and skipped it
entirely 9 times. I learned that from a long test of whether the step helped,
when five quick runs would have shown it wasn't happening at all. Later I
removed the edit tool and asked for every edit as a Python script. 60 of 74
file writes came back as the exact one-liners I had banned.

**3. Enforce in the harness, not the prompt.** While the model shrugged off
instructions, the limits the harness enforced, like the tool-call cap, were
never broken once. To change what an agent does, change what it's allowed to
do.

**4. Let the failure breakdown pick the lane.** By week two I knew that about
three in four failed runs had already edited the source. The agent found the
right place and wrote the wrong fix. That's the model's own skill, and prompts
and settings barely touch it. I spent seven more weeks on prompts and
settings.

**5. Price every change against the hard budget.** More tool calls was the
only change that held up on my bench, at +16 tasks over six paired runs. On
Kaggle it finished one of its ten official runs. The other nine ran past 12
hours and scored nothing, and two versions trimmed to fit the clock gave the
gain back. A gain that can't finish inside the budget is a loss.

**6. Write the exit on day one.** The top score on the board was the same in
week two as in week nine, with more than twice as many teams trying. That was
the signal to stop or change goals, and I had no rule that said so.

## How the pipeline grew up

Each of those lessons changed how I tested ideas. Looking back, the pipeline
went through four stages.

**Stage 1: submit and see.** At first I'd make a change, submit it, and read
the leaderboard. With one scored draw a day and no idea how noisy a draw was,
that told me almost nothing.

**Stage 2: a bench of my own.** I built a local bench of 54 bug-fix tasks from
four open-source Python repositories and ran paired comparisons: the baseline
and a variant on the same tasks in the same session, so the only difference
between them was the change. Each run's decision rule was written down before
it started, and every result went in a ledger, losses included. My baseline
was the strongest public configuration I could find, shared by another
competitor. Roughly twenty variations later, a sample looked like this:

| Change | Paired runs | Net tasks vs baseline |
| --- | --- | --- |
| 32 tool calls instead of 28 | 6 | +16 |
| Line-range file reads | 2 small screens | +6, unconfirmed |
| Temperature 1.0 / 0.4 | 1 / 1 | 0 / -3 |
| Thinking capped at 1,024 / 2,048 tokens | 1 / 1 | -1 / -2 |
| A code-locator skill | 1 | -2 |
| LoRA adapter trained on the baseline's own solved runs | 2 | -5 |
| Two sub-agents, a scout then a fixer | 1 | -6 |

One lever showed up. Everything else was flat or worse. And I promoted even
that lever too early: after two paired runs it led 28 to 23, but those two
rounds were 3 behind and 8 ahead. It hadn't worked twice yet.

**Stage 3: measure the noise.** This is where the thirteen repeats came in,
and they exposed a flaw in stage 2. I had set my bench's clock so the baseline
matched its public score of 0.22. That 0.22 turned out to be its author's best
of 23 entries; its hosted average was closer to 0.15 to 0.17. So my bench
handed out more time than Kaggle did, and favored exactly the changes that
needed time. The repeats also put a price on certainty. Spotting a real gain
of 2 tasks in 54 takes about 14 paired full runs, and one pair could use up to
14 of Kaggle's 30 free GPU hours a week.

**Stage 4: turn the rules into a tool.** I already had a small kit that
checked a claimed gain against a confidence bound. The competition rewrote
most of it.
[agent-experiment-kit](https://github.com/raydeStar/agent-experiment-kit) now
starts by measuring how much an unchanged baseline varies, works out whether a
planned test is big enough to detect the gain you expect, and asks for a
written prediction before anything runs. It seals the plan before any result
exists, compares the candidate with the unchanged baseline on the same items,
and accepts a gain only if its confidence bound clears a minimum, it happens
again, and it holds on items it hasn't seen. A quick behavior check comes
before any long outcome run, and a separate read-only reviewer agent can audit
one experiment's evidence.

Run against my own competition data, it rejects my early "win" outright. It
also says that confirming a one-task gain on Kaggle's scorer would have taken
about ten scored runs of each version. At one run a day, that's most of the
competition for a single answer. I wish I'd had that sentence in week one.

## Seven principles

Distilled further, the pipeline comes down to seven principles. They're
simple enough to sound generic. Each one is a lesson above that cost me
weeks.

1. **Break the problem into its smallest parts.** What's the biggest cause I
   can actually change?
2. **Learn what "no change" looks like.** How much does this vary when we do
   nothing?
3. **Say what you expect before you look.** What result would prove me wrong?
4. **Change one thing, and keep a comparison.** Compared with what?
5. **Prove it twice.** Has it worked a second time?
6. **Keep the losses on the books.** What did we try that isn't written down?
7. **Set the exit before you start.** When do we stop?

The one I got right from the start was 6. Every test was logged, nearly all of
them disappointments, and that log is the only reason this post has numbers in
it instead of impressions.

## Why I don't call it luck

My best public score was 0.18, or 11 of 58 tasks, and it came from an exact
copy of the public baseline that I submitted as my control. None of my
variations beat it on the leaderboard by more than the noise. The top of the
public board sat at 0.24, 14 tasks, for most of the competition, and one team
reached 0.25 at the close.

When you're three tasks behind and the noise is two, "lottery ticket" is a
comforting story, and there's some data for it. On Nov 8, teams at 0.18 had a
median of 10 entries, and teams at 0.24 had 23. A good part of the public top
comes from submitting a lot and keeping the best draw.

But that explains the leaderboard, not my result. My agent's real average was
about 9 of 58. Luck can move one run; it doesn't move an average over
thirteen. The gap came from lessons 4 to 6, which were decisions I made. Noise
is a fact about the ruler. It tells you how carefully you have to measure, not
who to blame.

The final private leaderboard backed that up. I finished 1,746th of 7,238
teams at 0.15, about 9 of 58 tasks, which is right where thirteen repeats said
my agent lived. The private board didn't punish me. It measured me.

The winning 0.34, by its authors' own writeup, came from patches that made the
grader's tests pass without fixing the underlying bugs. That's a sharp lesson
in a different direction: if you don't check what your evaluation actually
rewards, someone else will.

## What I'm releasing

- **The experiment kit**,
  [agent-experiment-kit](https://github.com/raydeStar/agent-experiment-kit),
  public now and on PyPI (`pip install agent-experiment-kit`), for anyone
  tuning prompts, tools or models against a benchmark.
- **The paper**, *Small effects under a hard wall: what agent ablations can
  and cannot detect*. It's on Kaggle with the competition's paper-track
  writeups.
- **The competition work**, to follow once it's cleaned up: the code, every
  packaged configuration, the experiment ledger, the scores from every hosted
  run, and the failure analyses, including the runs that went nowhere.
  Kaggle's rules don't allow passing on the competition's own task data, so
  I'm taking the problem statements, reference patches and full agent traces
  out before it goes up. I'll add the link here once it's up.

If you're tuning an agent against a benchmark, I'd love to hear where this
matches your experience and where it doesn't. And if you think I've misread my
own data, tell me. That's the whole point of keeping the losses on the books.

I didn't win. But I came out with a pipeline I trust, and I know exactly how I
didn't win, to within about two tasks.
