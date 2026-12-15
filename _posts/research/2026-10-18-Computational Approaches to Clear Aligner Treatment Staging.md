---
title: Computational Approaches to Clear Aligner Treatment Staging
date: 2026-10-18 12:00:00 +0800
categories: [Research]
description: Exploring how software plans tooth movement for clear aligners using path planning, machine learning, and force simulation, and why those plans can be hard to predict in practice.
---

Clear aligner treatment is planned on a computer long before the patient wears the first aligner. The plan lays out which teeth should move, in what direction, and in what sequence. I wanted to understand how software plans those movements and how much of that planning accounts for how teeth actually move.

One number made me curious. In a 2020 study of 38 Invisalign patients, the teeth achieved about half of the planned movement on average [1]. If the plan and the result can be that far apart, what is the software actually calculating?

## The Problem in Brief

A clear aligner plan starts with a digital scan of the teeth and a target arrangement. The path between the two is divided into stages, with an aligner made for each stage. Deciding which teeth move, how far, and in what order is called staging. With braces, an orthodontist can adjust the appliance at a visit. With aligners, a change to the plan can mean taking a new scan and making a new set [2, 3].

Two ideas explain why staging is more than cutting a path into equal pieces. The first is bone remodelling. When an aligner applies force to a tooth, it compresses the periodontal ligament in some areas and stretches it in others. Over time, bone is resorbed and rebuilt around the root, allowing the tooth to move. The second is anchorage. When an aligner pushes on one tooth, other teeth help resist the reaction force. Those teeth can shift too, which is why the choice of which teeth move together matters [2, 3].

A narrative review breaks this down into two levels [3]. **Macro-staging** looks at the whole arch and asks which teeth should move together and which should provide anchorage. **Micro-staging** looks at each tooth and asks which movements can be combined. For example, the plan might open up space before rotating a crowded tooth into it.

![Two phases of a clear aligner sequence alongside close-ups of pure and hinge rotation](/assets/img/macro-micro-staging.png){: width="600" }
*Two phases of an aligner sequence (left) and a close-up comparing pure rotation with hinge rotation (right). Adapted from Figure 9B–C in [Martínez-Lozano et al. (2024)](https://doi.org/10.3390/app14156690).* 

## Three Ways Software Approaches Staging

A way to picture the difference is to imagine getting a heavy sofa out of a crowded room. You could plan a route that avoids the other furniture **(Approach 1)**, watch how other people have moved sofas through similar rooms **(Approach 2)**, or work out where to push and what pushes back **(Approach 3)**.

### Approach 1. Geometric path planning

The software represents each tooth as a 3D object with a starting position and a target position. It searches for paths that let the teeth move without overlapping along the way [5], [6]. This matters because a tooth might fit at both ends of its path and still run into a neighbour in between. For example, a tooth could have room to sit upright in its final position but need extra clearance as it rotates. A geometric planner can check those intermediate positions and help work out whether a neighbouring tooth needs to move first.

![Overlapping teeth and their adjusted positions](/assets/img/geometric-path-planning.webp){: width="600" }
*Tooth overlap (left) and its correction (right). Arrangement based on Figure 6 in [Ma et al. (2025)](https://doi.org/10.1371/journal.pone.0327498).*

### Approach 2. Learning from data

A learning-based system is trained on examples of existing staging plans. It learns patterns in how movements are sequenced and uses them to propose a plan for a new case. One way to do this is to predict a few stages at a time, then use those predicted positions as the starting point for the next set [7]. If a movement was usually delayed until space had been created in similar cases, the model might propose a similar sequence. Its training examples show how those cases were **planned**. To find out how closely the teeth followed those plans, you’d need measurements from treatment.

### Approach 3. Calculating forces

A force-based model estimates how the aligner transfers forces between teeth. It uses approximate stiffness values to calculate how much each tooth would shift or rotate in the model, then repeats the calculation in small steps to generate a path [2]. This brings anchorage into the calculation. When the model simulates moving one tooth, it also accounts for the forces on the teeth providing support. The resulting path depends on the model’s assumptions about the aligner and each tooth’s resistance to movement.

![Flowchart of the force-driven staging model](/assets/img/force-driven-model.png){: width="800" }
*Forces and moments guide each update to tooth position and angle. Adapted from Figures 1B, 2E, 3B, and 4 in [Yang and Cheng (2025)](https://doi.org/10.3390/bioengineering12020111).*

| Approach | Main question |
| --- | --- |
| Geometric path planning | Is there enough room for the teeth to move along this path? |
| Learning from data | How have similar movements been sequenced before? |
| Calculating forces | Which teeth would the aligner push, and how might they respond? |

## Could the Approaches Be Combined?

Each approach answers a different question. The geometric methods ask how teeth can reach their targets without colliding [4, 5]. The learning methods ask what movement sequences look like in existing plans [6, 7]. The force-based method asks how teeth might move under a simplified model of the aligner’s forces [2]. Some methods already overlap. One preprint uses reinforcement learning to search for paths while accounting for the geometry of the teeth [8].

I wondered whether a system could generate several possible staging sequences, use a force model to compare them, and show the orthodontist the trade-offs. For example, one sequence might use fewer aligners by moving more teeth together. Another might keep more teeth available for anchorage. Which sequence makes more sense would depend on the case.

## Why Real Teeth Are Harder to Predict

A digital scan can show where a tooth is, but it cannot show how quickly the bone around it will remodel. The force-based model also uses approximate stiffness values to represent how much teeth resist movement [2]. And even if the model had better estimates, it would still have to account for how consistently the patient wears the aligners.

This matters when a tooth falls behind. The same gap between the scan and the plan could come from an aligner that fits poorly, inconsistent wear, or a movement that is simply harder to achieve than expected. Measuring the gap is one problem. Working out what caused it is another.

## Where This Could Go Next

The idea that interests me most is a plan that can be adjusted as treatment progresses. If teeth stop following the plan, an orthodontist can take a new scan and order a revised set of aligners [3]. I wondered whether software could make that feedback loop more useful by comparing scans with the plan at selected points, flagging teeth that are falling behind, and proposing changes for the orthodontist to review.

A thermostat follows a similar principle. It measures what actually happened before deciding what to do next. For aligners, I would want the software to show which teeth fell behind and why it proposes changing their sequence. The orthodontist could then check whether the change makes sense for the patient.

## References

1. Haouili N, et al. [Has Invisalign improved? A prospective follow-up study on the efficacy of tooth movement with Invisalign](https://doi.org/10.1016/j.ajodo.2019.12.015). *American Journal of Orthodontics and Dentofacial Orthopedics*. 2020.
2. Yang S, Cheng Y. [Force-Driven Model for Automated Clear Aligner Staging Design Based on Stepwise Tooth Displacement and Rotation in 3D Space](https://doi.org/10.3390/bioengineering12020111). *Bioengineering*. 2025.
3. Martínez-Lozano D, Castellanos-Andrés D, López-Jiménez AJ. [Staging of Orthodontic Tooth Movement in Clear Aligner Treatment: Macro-Staging and Micro-Staging—A Narrative Review](https://doi.org/10.3390/app14156690). *Applied Sciences*. 2024.
4. Du X, Yu T, Chen K. [An orthodontic path planning method based on improved gray wolf optimization algorithm](https://doi.org/10.1007/s00500-023-08924-0). *Soft Computing*. 2023.
5. Liu Y, et al. [A Potential Field Method for Tooth Motion Planning in Orthodontic Treatment](https://doi.org/10.1109/TVCG.2025.3567299). *IEEE Transactions on Visualization and Computer Graphics*. 2025.
6. Ma J, et al. [Neural Orthodontic Staging: Predicting Teeth Movements With a Transformer](https://doi.org/10.1109/TVCG.2024.3504866). *IEEE Transactions on Visualization and Computer Graphics*. 2025.
7. Fan Y, et al. [Collaborative Tooth Motion Diffusion Model in Digital Orthodontics](https://doi.org/10.1609/aaai.v38i2.27935). *Proceedings of the AAAI Conference on Artificial Intelligence*. 2024.
8. Li Y, et al. [3D Geometric Tooth Alignment Planning via Deep Reinforcement Learning](https://arxiv.org/abs/2607.14544). *arXiv preprint*. 2026.