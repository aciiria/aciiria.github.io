---
title: Computer-Aided Detection (CADe) in Dental Radiography
date: 2026-10-18 12:00:00 +0800
categories: [Research]
description: How computer-aided detection (CADe) AI spots early cavities on bitewing X-rays, what clinical trials show, and where its limits lie.
thumbnail: /assets/img/thumbnails/pips-sweeps.png
---

Dental caries is one of the most common problems dentists deal with, but finding it isn’t always easy. Some cavities show up in a normal check-up. Others form on surfaces a dentist can’t see or reach properly, especially between two teeth that are pressed close together. These are called proximal caries, and bitewing X-rays are one of the main ways dentists look for them.

Reading a bitewing takes real judgement, though. Early lesions can be faint, and it can be hard to tell them apart from normal tooth anatomy. That is why there is growing interest in computer-aided detection (CADe), a type of AI that scans a medical image and highlights areas that might be abnormal. It doesn’t make the diagnosis. It points out spots for the dentist to look at more closely.

So I wanted to find out how reliably AI can spot caries on bitewings, and whether it actually makes dentists better at finding them. This post looks at how these systems work, what trials with dentists have shown, and whether that adds up to better care.

## What Caries Looks Like on a Bitewing

Dental radiographs produce images based on differences in how much X-ray radiation passes through different tissues. Structures that absorb more radiation appear lighter, or radiopaque, while those that allow more radiation to pass through appear darker, or radiolucent. Enamel, which is highly mineralised, appears particularly radiopaque, while dentin is relatively less radiopaque.

Dental caries develops through the demineralisation of tooth tissue, as acids produced by bacteria in dental plaque dissolve minerals from the enamel and dentin. As mineral content decreases, the affected region becomes less radiopaque and may appear as a darker area on a radiograph. These changes allow dentists to identify lesions that might otherwise be difficult to observe clinically.

Proximal caries is particularly relevant to radiographic detection because it develops on the surfaces between adjacent teeth. These areas are difficult to inspect directly, especially when the teeth are in close contact. On a bitewing radiograph, an early proximal lesion may appear as a small radiolucent area beneath the contact point. As demineralisation progresses, the radiolucency may extend deeper into the enamel and eventually reach the dentin.

However, radiographic appearance does not provide a complete picture of a lesion. Although an X-ray can indicate the extent of mineral loss, it cannot independently establish whether a lesion is currently active, whether the tooth surface has cavitated, or whether restorative treatment is necessary. For example, an early non-cavitated lesion may be managed through preventive measures and monitoring rather than immediately requiring a filling. Dentists therefore interpret radiographic findings alongside clinical examinations and other patient-specific information.

This distinction is important when considering AI-assisted detection. A system may successfully identify a radiolucent region associated with caries, but recognising a potential lesion is only one part of the diagnostic process. Determining its clinical significance still requires professional judgement.

## How AI Detect Caries on an X-Ray

Most CADe systems use deep learning, especially convolutional neural networks (CNNs). Nobody gives the model a rule like “look for a dark area under the contact point”. Instead, it is trained on a large collection of X-rays where expert dentists have already marked the lesions, and it adjusts itself to learn the patterns that go with those markings.

Once trained, it can look at a bitewing it has never seen before and highlight anything suspicious with a box, a coloured overlay or another marker, sometimes with a probability score. The dentist then weighs that against the X-ray itself, the examination and the patient’s history.

One bit of terminology I came across: CADe flags where something might be, while computer-aided diagnosis (CADx) goes a step further and tries to classify or describe what it finds. Real products vary, so it’s worth checking what a given system actually does.

There is one catch. A model only knows what it was trained on. If most of its training images came from one population, one type of machine or one clinic, it may not work as well elsewhere. Different equipment, exposure settings, image quality and patients all change how an X-ray looks. A model can do well on images similar to the ones it was built on (internal validation), but testing it on independent images from other institutions is stronger evidence that it will work in real clinics.

## How the studies tested it

To see whether AI really helps, researchers have run trials where dentists read the same kind of bitewings with and without AI support, and then compared what they found. In one randomised trial, dentists read some images with an AI tool and some without. A second study, called ADEPT, split dentists into two groups, with one group getting on-screen prompts from an AI tool built to find early lesions in the enamel.

In both studies, dentists who had AI support found more of the early lesions than dentists who didn’t. In everyday terms, that is higher sensitivity: dentists caught a bigger share of the lesions that were really there. That could be useful if the software works like a second pair of eyes, pointing out things that are easy to miss.

Flagging more areas can also mean flagging more that don’t matter, which is where specificity comes in. If specificity drops, dentists spend more time checking false alarms. In ADEPT, dentists using AI did mark more healthy surfaces as suspicious. Some of the ADEPT authors work for the company that makes the software, which is worth keeping in mind.

## Future Work

Both studies used sets of existing X-rays rather than real patients in real appointments [1][2]. That is the gap between diagnostic performance (how well dentists read images) and clinical usefulness (whether patients end up better off). The studies show AI can change what dentists notice, but not yet that it leads to better treatment decisions or healthier teeth.

I would like to see studies in working clinics that follow patients over time and use X-rays from different machines and practices. The question is no longer just whether AI can see caries. It is whether it can do that reliably in different clinics, and in a way that helps dentists make better decisions.

## References

1. Mertens S, Krois J, Cantu AG, Arsiwala LT, Schwendicke F. Artificial intelligence for caries detection: randomized trial. *Journal of Dentistry*. 2021;115:103849. <https://doi.org/10.1016/j.jdent.2021.103849>
2. Devlin H, Williams T, Graham J, Ashley M. The ADEPT study: a comparative study of dentists' ability to detect enamel-only proximal caries in bitewing radiographs with and without the use of AssistDent artificial intelligence software. *British Dental Journal*. 2021;231(8):481–485. <https://doi.org/10.1038/s41415-021-3526-6>

