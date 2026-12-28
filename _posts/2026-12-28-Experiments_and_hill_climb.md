---
layout: single
sidebar: true
author_profile: true
title: "Experiments, Hillclimb, and Evals!"
excerpt: "Iterative eval-driven engineering and fixed evaluation dataset with targeted change at a time"
description: "How to optimize/test your ML + rules hybrid for potential improvements"
tags: ["LLM", "Eval", "Python", "systemdesign"]
published: true
comments: true
header:
  teaserlogo:
  teaser: /images_1/hillclimb.png
  image: /images_1/hillclimb.png
  caption: "courtesy: OpenAI"
gallery:

  - image_path: ''
    url: ''
    title: ''
---

Hi All,

Recently I inherited a pipeline with a shape every applied ML engineer recognizes instantly. On one side there was a shiny machine learning model spitting out probabilities between zero and one. On the other was a stack of business rules. Gluing those two worlds together was a single line of code someone had written years earlier and quietly never touched again.

And it was... meh.

Not broken. Just aggressively fine. Like ordering the exact same deli sandwich at the same corner café every Tuesday—you know what you’re getting, and you’re quietly leaving every interesting flavor on the table.

## 1. The static weight trap

When an output of the solution feels lukewarm, the reflex is to stare harder at the model. Swap logistic regression for gradient-boosted trees. Add 12 new timing features. Tune the learning rate until the validation loss looks prettier. Instead, I poked at the glue line. I’d nudge the constant, check the metric on the validation set. And every single time it hit production like environment, lift at the top 10% would wobble—up one week, down the next. I stopped trusting tweaks.

*“Wait—what if one weight doesn’t fit every lead? What if rules matter way more for some segments, and the ML model matters more for others?”*

## 2. Hillclimbing, stripped down to the studs

I didn’t spin up an K8S cluster. I didn’t install Optuna, Ray Tune, or a Bayesian model. I had a plain notebook, 12 months of historical leads, and one honest number on the wall: **conversion rate inside the top xx% of scored leads**.

I started very simple. Turn the ML model all the way off. Pure rules (w_ml = 0.00, w_rules = 1.00). Rank every lead. Measure conversion in the top slice. Write the number down. Then give the ML model the tiniest possible nudge. Better? Keep it. Worse? Throw it away. Try another 0.05 step. Rinse, repeat, watch the line move upward.

No gradients. Just a little loop asking one question over and over: *did this blend convert more real leads in the slice we actually call, or didn’t it?* One important thing to remember here is that I am back testing for all the historical leads and actual slots for clear winners, not one off.

## 3. The non-ML wins that surprised me

Once you actually stare at the scoring glue with fresh eyes, you start finding unglamorous, non-ML quirks. 

First, someone had wrapped the model’s propensity output in a well-intentioned “safety cap” years ago. The goal was to keep the model humble. What it actually did was squash genuinely red-hot leads and lukewarm leads onto the exact same flat shelf of tied scores. Simply uncapping the propensity score let the very top of the queue separate real conviction from curiosity again. Second, I tested a dead-simple recency boost etc

## 4. Three rules to keep in mind (or in agent skill :))

**1. Start stupidly simple**

Skip the AutoML scaffolding. Perturb one weight by 0.05 in a plain script, measure the metric, keep it if it improves across.

**2. Split chronologically, never randomly**

Leads arrive in time but late. Keep a clean chronological search slice and a sealed future holdout that never sees the optimizer until the very end.

**3. Keeping run ledger**

You don’t need an experiment-tracking platform to stay intellectually honest during a hillclimb. You need a discipline and a single append-only file.

Thanks,
Ashish
