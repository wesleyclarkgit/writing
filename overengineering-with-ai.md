---
title: "Overengineering with AI: what I learned from adding Jev and taking it out"
description: I added an AI model called Jev to my sports prediction platform. It worked well, then I found that simpler methods worked just as well and cost less.
date: 2026-12-21
image:
  path: /assets/overengineering-with-ai.png
  width: 1200
  height: 627
  alt: "Overengineering with AI: what I learned from adding Jev and taking it out, by Wesley Clark"
---

I’m the engineer behind a prediction platform for daily fantasy sports. It covers ten sports, from the NFL to tennis. It pulls in live odds and injury news, then plays each game out in simulation, up to a million times. It estimates which players everyone else will pick, searches through huge numbers of possible lineups, and chooses the ones that best fit how each contest pays. When the games are over, it grades its own predictions against what really happened. I’ve worked on every layer of it: the simulation engine in Rust, the models in Python, the cloud infrastructure on AWS, and the website customers use.

In September I added an AI model called Jev to the middle of that. It turned out to be great at classification, so I put it to work. Then I found that simpler, traditional methods worked just as well and cost less. I overengineered it, and I’m glad I did, because building with it is how I learned what it’s good for.

## What Jev is

Jev is a model from [TypeSafe](https://docs.typesafe.ai/concepts/system-one). It reads plain language the way an LLM like ChatGPT or Claude does, but it doesn’t write anything back. You can’t chat with it, and it won’t draft an email or explain itself. You give it a situation and a question, and it gives you a decision.

**An LLM writes. Jev picks.** A traditional LLM builds its answer one small piece of text at a time. Each piece is called a token, and each new one depends on the ones before it. That’s why an LLM can say almost anything, and it’s also why it can be awkward inside a program. If I ask what kind of contest something is, I might get “satellite”, or “This looks like a satellite”, or a whole paragraph. You can make an LLM fill out a form instead, and I was doing that, but my code still had to check that it filled it out correctly.

With Jev, I write the possible answers first and it can only choose from my list. I gave it a contest called “NFL Showdown Satellite to $20 NFL Fantasy Football Millionaire” and five labels to pick from. It came back with “satellite” and a confidence of 0.91, in 90 milliseconds. There was no sentence to read and nothing to clean up.

**It tells you how sure it is.** Every option on the list comes back with a probability. If you ask an LLM how confident it is, the number it gives you is usually just more text it wrote. Jev is [trained for this part](https://docs.typesafe.ai/introduction/machine-learning-primer). The goal is that when it says 80% across a lot of questions, it’s right about 80% of the time. That isn’t a promise about any single answer, but it gives your code something to act on.

**It’s consistent.** Jev isn’t perfectly deterministic, so asking the same question twice can move the numbers a little. But the list of answers never changes, and the decisions rarely do. In [TypeSafe’s own test](https://docs.typesafe.ai/cookbooks/consistency_choice_cookbook) on borderline cases, its shakiest decisions changed about 4% of the time when they asked again. That was steadier than every LLM they compared it to. If you’re building software around the answer, that matters a lot.

**It still uses tokens, but you only pay to send them.** Everything Jev reads is counted in tokens, the same as an LLM. The difference is on the way out. You get back a short structured answer instead of paragraphs, and TypeSafe [doesn’t charge for output](https://docs.typesafe.ai/models). My biggest test was about 5,100 requests and 2.2 million tokens. It cost nine cents.

**It doesn’t think out loud.** Reasoning models work through a problem step by step before they answer. TypeSafe calls Jev a “System One” model, after the fast, intuitive kind of thinking in Daniel Kahneman’s *Thinking, Fast and Slow*. You don’t get an explanation, but you get an answer fast, and for a lot of jobs that’s a good trade.

|  | Traditional LLM | Jev |
| --- | --- | --- |
| What you get back | Text it writes | A choice, a score, or the probability of a yes |
| Possible answers | Almost anything | Only the ones you define |
| How sure it is | Usually a number it writes if you ask | A probability with the answer |
| Explains itself | Yes, if you ask | No |
| What you pay for | Text in and text out | Text in |
| Best at | Writing, reasoning, open questions | Fast, narrow decisions |

So Jev isn’t a smaller chatbot. It’s closer to a function you can call when the input is messy language and the answer has to be one of a few things.

I had just installed it and I was looking for places to use it. I tried it on three jobs, and each one taught me more about where it fits.

## Try one: predict the players

First I asked it to judge player upside from my numbers: salaries, projections, projected ownership. I graded it on seven contests that had already finished, using rank correlation with what each player actually scored.

| Signal | Correlation with actual points |
| --- | --- |
| Player salary | 0.21 |
| My own projection | 0.19 |
| Jev’s upside score | 0.12 |

Predicting from numbers wasn’t its strength, and [TypeSafe says so](https://docs.typesafe.ai/model-jaggedness): keep the math in code. That was good to learn early, because it pointed me at what Jev does best, which is sorting things that are described in words.

## Try two: classify the lineups

Next I played to that strength. Code handled all the math and described each lineup in words: who the captain was, how the lineup was stacked, how popular it was. I added a few lines of strategy notes and asked Jev one question: is this a lineup that profits?

It worked much better. I tested it on 3,000 lineups from a real Thursday night contest. The group it liked least profited 3% of the time. The group it liked most profited 34% of the time.

It was the same model. What changed is that I had turned a math problem into a classification problem.

I wanted to know how much of that came from my notes, so I wrote them out as a five term formula and ran it on the same lineups. Then I added two more slates.

The score here is AUC. A coin flip gets 0.50 and a perfect ranking gets 1.00.

| Method | Thursday night | All three slates |
| --- | --- | --- |
| Five term formula | 0.69 | 0.64 |
| Jev | 0.67 | 0.59 |
| My projection alone | 0.56 | 0.57 |

Jev took a few lines of plain English and turned them into a working lineup classifier. It even came out a little ahead of my own projection. The formula did slightly better than both, though, and it runs for free. Three slates is a small sample, but that was my first hint about where this was going.

## Try three: label the contests

This is where Jev really clicked.

Contests pay out differently. A double up pays about half the field the same amount. A tournament pays a few people a lot. A satellite pays you a ticket into another contest. Each one calls for a different kind of lineup, so the builder needs to know which is which.

A general purpose LLM was doing that job. Jev was a natural fit: a fixed list of labels, a confidence score, and all 221 test contests done in about five seconds. It agreed with my existing rules on 97.7% of them. On the five where they disagreed, Jev was right and my rules were wrong.

A later, much bigger test backed that up. Across 2,813 DraftKings contests and 8,315 from FanDuel, it got all 857 satellites right, and all 1,383 FanDuel head to heads. The misses I found were mostly my own doing. I never gave it a label for winner take all contests, so it couldn’t pick one. And I had set anything it wasn’t sure about to “tournament”, which threw away some answers it had right.

Building with it is how I figured out what it’s for. When the input is language and the answer is one of a few labels, Jev is predictable in a way a chat model isn’t. It always answers from the list, it stays steady from one run to the next, and it tells you how sure it is. So I implemented it.

## Then I found a simpler way

A month later I looked at what it had been doing. Of my own contests, 479 had gone through that planner. Jev called 476 of them tournaments and 3 of them satellites. It was doing its job. The job was just a lot easier than I had thought.

I also had something better than the contest’s name to go on. For DraftKings contests I can pull the payout table automatically, and the table says exactly how the contest pays. For FanDuel I copy it in from the contest page. Once you have that table, a handful of traditional checks will do. Simplified, they look like this:

```python
if field_size == 2:
    kind = "head to head"
elif prize_is_ticket:
    kind = "satellite"
elif every_paid_place_wins_the_same:
    kind = "cash" if paid_places / field_size >= 0.4 else "flat"
else:
    kind = "tournament"
```

Jev was already cheap, but this costs nothing to run. It also doesn’t need any of the things I had built around the model:

- an outside API and a key to manage
- a client and a planner module, about 400 lines between them
- a confidence cutoff, with a default label for anything below it
- the old LLM, kept around as a backup in case Jev failed
- a health check to prove the whole thing was connected

Having the table also opened up a better idea. The builder now scores lineups against the payouts themselves: how many places pay, and how much each jump is worth. I haven’t proven that it makes more money yet, but it’s simpler, and I can follow every choice it makes.

NFL, NBA and NHL builds run this way now. Baseball and MMA still use Jev.

## What I learned

1. **Match the model to the task.** Jev struggled when I gave it numbers to predict from. It was excellent when I gave it words and a short list of answers.
2. **Building with it is the fastest way to understand it.** I learned more from three real jobs than I would have from reading about it.
3. **Then try the simple version.** A five term formula and a payout table did these jobs just as well, for less.
4. **Check what you already have.** If your data holds the answer, you don’t need a model to find it.
5. **Count everything you add.** The API calls cost pennies. The code around them was the real price.

I’d use Jev again. It’s a great fit when the language is messy, the list of answers is short, and nothing in your data already settles the question. Think support messages, reviews or news reports. I overengineered this one, but now I know exactly when I’d reach for it.
