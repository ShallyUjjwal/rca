# Why are new Duolingo users dropping out of onboarding?

**Product management case study #2 · by [Your name]**

New users are abandoning onboarding. I worked through where it breaks, what changed, and what I would do about it.

| | |
|---|---|
| **Company** | Duolingo |
| **Problem** | Onboarding completion fell from 46% to 33% in four weeks |
| **Method** | Ruling out causes, A/B test read, funnel breakdown, fix and measurement plan |

> **About the data:** the numbers are illustrative, not taken from Duolingo. They are only set up to run the analysis.

---

## The short version

New users are abandoning onboarding: completion fell from 46% to 33% in four weeks. I first checked whether the drop was tied to a place or a platform, whether a competitor or outside factor was involved, and whether we had shipped any change.

It was similar across markets and across iOS and Android. There was no outage and no competitor launch, but an onboarding experiment on the first lesson had started at the same time as the drop.

The A/B test showed that the new lesson finished at 51%, against 83% for the old one. The biggest loss was at the microphone request. My fix is to make the microphone optional first, then shorten the lesson, one change at a time.

Seven-day retention isn't available yet, so this is a leading hypothesis, not a confirmed cause.

## 1. Understanding the problem

Before looking at data, I asked what exactly was being reported:

| Question | Why it matters |
|---|---|
| What counts as "finished onboarding"? | Finishing the first lesson, or also creating a profile? |
| Fewer than when, and by how much? | I need a baseline to compare with |
| All new users or only some? | Platform, country, experience level |
| Fewer people starting, or quitting partway? | A drop in installs is a different problem |
| Did anything change recently? | Release, experiment, campaign |

I took "finished onboarding" as finishing the first lesson and creating a profile.

## 2. Ruling out the easy causes

I asked first whether the drop was tied to a place or a platform, and whether the app was working.

| Check | Answer |
|---|---|
| Location and platform | Similar across major markets, and similar on iOS and Android |
| App health | Crash rate, uptime and load times normal, no outage |
| App releases | One routine release about five weeks ago, nothing in onboarding |
| Competitors and outside factors | No competitor launch, no press issue, normal seasonality |
| Experiments | **Yes:** an onboarding experiment on the first lesson started about four weeks ago |

That left one clear lead: the experiment started at the same time as the drop. A change at the same time proves little, so I asked what the experiment was for and how it was run.

## 3. The experiment

- **What it is:** a new version of the first lesson that new users do right after setup.
- **What it changes:** it is longer, and it asks for microphone access at the start for a speaking exercise.
- **Why the team built it:** to get users speaking earlier, on the theory that they will learn more and stay longer.
- **How it was run:** new users were assigned at random, about half to the old lesson (group A) and half to the new one (group B).
- **What the team watched:** seven-day retention. Nobody was watching the lesson finish rate.

Because the split was random, I could treat a difference between the groups as a cause, not just a pattern, provided the groups were alike.

## 4. Reading the A/B test

I asked for the two groups side by side, and first checked whether they were comparable.

| Check | Group A (old lesson) | Group B (new lesson) |
|---|---|---|
| Share of new users | 50% | 50% |
| Platform, country, install source | same | same |
| Started the first lesson | 88% | 82% |
| **Finished the first lesson** | **83%** | **51%** |
| Median time to finish | 3.5 min | 5.5 min |
| Seven-day retention | not enough data yet | not enough data yet |

The groups are comparable, so the split is clean. Group B finishes far less often and takes about two minutes longer. A smaller drop also appears one step earlier, in people starting the lesson.

## 5. Finding where in the lesson people leave

I did not stop at the finish rate. I looked inside group B to see where people leave.

| Point in the lesson | Still in the lesson |
|---|---|
| Microphone request and first speaking exercise | 78% |
| After exercise 4 | 70% |
| After exercise 8 | 62% |
| After exercise 12 | 55% |
| Finished the lesson | 51% |

And by microphone permission:

| | Share of group B | Finished the lesson |
|---|---|---|
| Allowed the microphone | 60% | 72% |
| Denied the microphone | 40% | 20% |

**What this tells me:**
- **The microphone request is the biggest single drop,** 22 points at the start, and users who deny it almost all leave.
- **The length matters too.** After the first step, the lesson loses another 4 to 8 points every few exercises, and it takes two minutes longer.

Two things changed, so two different numbers point at them: the 22-point drop and the 20% versus 72% finish rate point at the microphone, while the steady losses and the longer time point at the length.

## 6. What I would do

| Priority | Action | Targets |
|---|---|---|
| First | Make the microphone optional, with a clear "I can't speak right now" choice | The 22-point drop |
| Second | Cut repeated exercises to shorten the lesson | The steady losses |
| Later | Ask for the microphone at the moment of the speaking exercise, with a reason | Permission timing |
| Ongoing | Add first-lesson finish rate as a guardrail on every onboarding experiment | Catching this earlier |

**One change at a time.** I would make the microphone optional first because it is the biggest drop, cheap to change and easy to reverse. If I launched both fixes together and finishing improved, I would not know which one worked. To tell them apart I would run separate groups: the current lesson, one with only the microphone made optional, and one with only the length cut. Comparing each with the current lesson shows what each change is worth.

**Acting before the retention data arrives.** Seven-day retention takes time to arrive, and waiting has a cost: about half of new users keep getting the worse experience, and users who leave over a basic problem are hard to win back. So I would take a cheap, reversible action now, like making the microphone optional, while still gathering evidence before calling the root cause.

## 7. How I would measure success

| Type | Metric | Why |
|---|---|---|
| Main | First-lesson finish rate | The number I want to move |
| Supporting | Share of users who skip the microphone, and how many of them finish | Shows the fix is working |
| Supporting | Drop-off at the first exercise | Checks the 22-point drop shrinks |
| Guardrail | Seven-day retention | Skipping must not make people leave later |
| Guardrail | Share who do a speaking exercise later | The experiment's goal was early speaking, so I should not lose it entirely |

**A trade-off I would not skip:** the new lesson might teach people more, or help them stay. A lower finish rate does not mean the experiment failed. I would investigate which step users leave and why, including their feedback, and check whether users who finish the new lesson retain better after seven days.

## 8. What I learned

I learned to act within a limited time and with limited data. In a live product, waiting for a full report can lose customers, and users who leave over a basic problem are hard to win back. So I would take a cheap, reversible action first, like making the microphone optional, while still gathering evidence before I call the root cause.

## 9. What I would do differently

1. **Ask about recent changes and experiments first,** before looking at places and platforms. I found the experiment fairly late, and a sudden drop that starts on a specific date is usually a change we made.
2. **Follow a fixed order:** define the metric, check what changed, split by segment, read the funnel, form a hypothesis, then act. I asked good questions, but not in that order, and a clear order would have got me to the cause faster.

## 10. What I am unsure about

- Seven-day retention is not back, so this is a leading hypothesis, not a confirmed cause.
- The new lesson may teach more or keep users longer, so I would not call it a failure.
- I have not separated the microphone effect from the length effect with real data. I would do that with the separate groups described above.
- The figures are illustrative, not Duolingo's.

---

*A practice case study using illustrative figures, not Duolingo's actual data.*
