---
title: Computational Approaches to Clear Aligner Treatment Staging
date: 2026-10-18 12:00:00 +0800
categories: [Research]
description: Exploring how clear aligner software plans tooth movements using path planning, machine learning, and force simulation—and why biological reality still complicates the predictions.
thumbnail: /assets/img/thumbnails/pips-sweeps.png
---
Clear aligner treatment is planned on a computer long before the patient wears the first aligner. Software determines how individual teeth should move, in what direction, and in what sequence across a series of aligners. I wanted to understand how these movements are planned computationally, and whether the resulting plans account for how teeth actually move.

One number made me curious. On average, clear aligners achieve only about half of the tooth movement they are designed to produce. If the plan and the result are that far apart, what is the software actually calculating? This post is what I found when I read about the methods that have been published.

## The Problem in Brief

A clear aligner plan starts with a digital scan of the teeth and a target arrangement. The path between the two is divided into stages, and each stage becomes one aligner in the series. Unlike braces, where an orthodontist can adjust the appliance at every visit, the whole sequence is planned and manufactured in advance. Deciding which teeth move, and in what order, is called staging. It is still largely done by technicians at aligner manufacturers, who spend at least 30 minutes on each case, and different technicians can propose different plans for the same patient.

Two ideas explain why staging is more than cutting a path into equal pieces. The first is biology: an aligner presses on a tooth, which compresses the periodontal ligament on one side and stretches it on the other. Cells then remove bone on the compressed side and build it on the stretched side. Teeth move because bone is rebuilt, which is slow, so each step has to be small. The second is anchorage. Every force has an equal and opposite reaction (Newton’s third law), so when an aligner pushes one tooth, something else is pushed the other way. A recent narrative review calls the principle “the core of the staging”: there should always be more anchorage value, meaning teeth that stay still, than teeth being moved.

That review separates staging into two levels. Macro-staging is the plan for the whole arch: which anchorage pattern to use, and whether movements work together or against each other. Micro-staging is the plan for each individual tooth: its movements in each plane, and whether they are compatible. Clinicians follow rules of thumb at both levels. Without skeletal anchorage, they move at most two teeth per half-arch at a time. They create space first and leave absolute vertical movements until last. They also know that some movements, such as rotating round teeth or moving roots a long way, are the least predictable.

## Three Ways Software Approaches Staging

When I looked for published work on automating staging, the methods fell into three distinct groups. A way to picture the difference is to imagine getting a heavy sofa out of a crowded room: you could plan a route that avoids every obstacle (Approach 1), watch thousands of other people move sofas and copy what they do (Approach 2), or work out who is pushing what and what pushes back (Approach 3).


| Approach | The idea | How it works |
| :--- | :--- | :--- |
| **1. Geometric<br> path planning** | Each tooth is an object that must<br>travel from its start to its target<br>without hitting its neighbours,like<br>planning a route on a map. | The software searches for paths<br>that are shortand free of collisions<br>between teeth. |
| **2. Learning<br>from data** | Show a computer many existing<br>treatment plans and let it learn<br>what a good plan looks like. | A neural network is trained on past<br>plans, then asked to produce a<br>plan for a new case. |
| **3. Calculating<br> forces** | Treat the aligner as an engineering<br>problem: work out the pushes<br>between teeth and let the physics<br>decide the movement. | Each pair of neighbouring teeth<br>pushes on each other, with every<br>push matched by an equal push<br>back. The software balances these<br>forces and moves the teeth a tiny<br>amount at a time. |


## Could the Approaches Be Combined?

Each approach answers a different question. The geometric methods ask how teeth can get to their targets without colliding. The learning methods ask what good plans usually look like. The force-based method asks what the aligner can physically do. In more general terms, that’s optimisation, machine learning and simulation, three things that often get lumped together as “AI”.

Each one also seems to miss something the others cover. The geometric methods [1, 2] don’t mention forces, at least in the abstracts I read. The learning method in [3] doesn’t model roots or bone. The force-based model [6] relies on approximate stiffness values. So I wonder if they could work together. A system could try lots of possible staging sequences, use a physics model to estimate the forces for each, score them, and pick the best one for the orthodontist to review. The scoring would be tricky, because the goals pull against each other: few unwanted movements, gentle forces, little loss of anchorage, and not too many aligners. The force-based paper [6] also suggests AI could tune its settings for each patient.

## Why Real Teeth Are Harder to Predict

Even a perfect mechanical model would run into biology. How fast a tooth moves depends on things a scan can’t show, like how stiff the ligament is, how dense the bone is, the person’s age, and whether they actually wear the aligners. A model can say a force should cause a certain movement, but that doesn’t mean the tooth will move that much. Mistakes can also creep in earlier. A poor scan or a segmentation error carries through every later step, and a learning system trained mostly on simple cases might struggle with unusual ones. That’s a general worry with learning systems rather than something I saw tested.

## Where This Could Go Next

The idea that interests me most is a plan that corrects itself. Today it works like a recipe: plan everything, make all the aligners, and hope the teeth follow. If they fall behind (orthodontists call this “loss of tracking”), the orthodontist takes a new scan and orders a corrected set. So a loop exists, but it’s slow and mostly manual. Imagine a scan after each stage, with software comparing the teeth to the plan, working out why they differ, and adjusting the next stages. A thermostat works the same way: it measures the temperature and corrects, instead of guessing how long to run the heating.

As far as I can tell, none of the papers I read tests this, so for now it’s an idea and not a proven tool. A system like this would also need to explain why it moves certain teeth first, so the orthodontist can check the reasoning. And deciding what counts as a good result (how much risk to accept, how long treatment takes, how the teeth finally meet) is for the orthodontist and the patient, not the software.

## References

1. Du, X.; Yu, T.; Chen, K. An orthodontic path planning method based on improved gray wolf optimization algorithm. *Soft Computing* 2023.
2. Liu, Y. et al. A Potential Field Method for Tooth Motion Planning in Orthodontic Treatment. *IEEE TVCG* 2025.
3. Ma, J. et al. Neural Orthodontic Staging: Predicting Teeth Movements with a Transformer. *IEEE TVCG* 2024.
4. Fan, Y. et al. Collaborative Tooth Motion Diffusion Model in Digital Orthodontics. *AAAI* 2024.
5. Li, Y. et al. 3D Geometric Tooth Alignment Planning via Deep Reinforcement Learning. *arXiv preprint*, 2026.
6. Yang, S.; Cheng, Y. Force-Driven Model for Automated Clear Aligner Staging Design. *Bioengineering* 2025.

