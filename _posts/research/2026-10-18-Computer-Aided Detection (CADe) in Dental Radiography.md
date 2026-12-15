---
title: Computer-Aided Detection (CADe) in Dental Radiography
date: 2026-10-18 12:00:00 +0800
categories: [Research]
description: How AI identifies proximal caries on bitewing radiographs and its implications for clinical decision-making.
---

Dental caries is one of the most common problems dentists encounter, but detecting it is not always straightforward. While some lesions can be identified during a routine examination, others develop on surfaces that are difficult to inspect directly, particularly between adjacent teeth. These are known as proximal caries, and bitewing radiographs are one of the main tools dentists use to detect them.

Interpreting a bitewing requires considerable judgement. Early lesions can be subtle and difficult to distinguish from normal tooth anatomy. This has led to growing interest in computer-aided detection (CADe), which uses artificial intelligence to highlight suspicious regions on radiographs for dentists to examine more closely.

I wanted to explore how AI recognises these subtle lesions and whether its assistance improves dentists’ ability to detect caries. More importantly, does detecting more lesions necessarily lead to better patient care?

## What Caries Looks Like on a Bitewing

Dental radiographs produce images based on differences in X-ray attenuation across tissues. Structures that attenuate more radiation appear lighter (radiopaque), while those that allow more radiation to pass through appear darker (radiolucent). Enamel, due to its high mineral content, appears more radiopaque than dentine.

Dental caries develops when acids produced by bacteria in dental plaque dissolve minerals from tooth tissue. As demineralisation occurs, the affected region attenuates less X-ray radiation and may appear darker on a radiograph.

On a bitewing, an early proximal lesion may appear as a subtle radiolucency beneath the contact point between adjacent teeth. As the lesion progresses, this radiolucency may extend through the enamel and into the underlying dentine.

![Annotated bitewing radiograph](/assets/img/bitewing.png){: width="600" }
*Bitewing radiograph showing tooth anatomy and proximal carious lesions. Adapted from [Alpine BioDental](https://alpine-biodental.ch/en/blog/common-problems/caries/).*

However, radiographic appearance alone cannot reliably establish whether a lesion is active, whether cavitation has occurred or whether restorative treatment is necessary. An early non-cavitated lesion, for instance, may be managed through preventive measures and monitoring rather than a filling.

## How AI Detects Caries on a Radiograph

Early computer-aided detection systems relied on predefined rules, such as differences in pixel intensity and edge detection, to identify abnormalities on radiographs. However, overlapping proximal surfaces, variations in tooth anatomy and phenomena such as cervical burnout complicate the distinction between caries and healthy structures.

Modern CADe systems use deep learning, commonly through Convolutional Neural Networks (CNNs). Rather than relying on manually defined rules, these networks learn from radiographs annotated by dental professionals. Successive convolutional layers extract increasingly complex features, from changes in intensity and edges to patterns of radiolucency within surrounding dental structures [1, 3].

Once trained, these models can analyse previously unseen radiographs. Depending on their architecture, they may localise suspected lesions using bounding boxes (**object detection**) or delineate their visible extent using pixel-level masks (**semantic segmentation**).

## Object Detection: Localising Carious Lesions

Object detection models identify suspicious regions by predicting rectangular bounding boxes. Faster R-CNN, for example, uses region proposals followed by classification and bounding box refinement [1].

In the particular implementation illustrated below, Faster R-CNN is paired with a secondary neural network, InceptionResNet-v2, to separate region localisation from caries classification:

- **Localisation:** Convolutional layers extract features from the radiograph, generating a feature map that retains spatial information. A Region Proposal Network (RPN) identifies candidate regions, which are subsequently classified and refined through bounding box regression.
- **Classification:** The localised regions are cropped into smaller images and passed through InceptionResNet-v2. A Softmax function converts the network's outputs into class probabilities for carious and sound regions. Regions classified as carious are then highlighted on the original radiograph.

![Object detection and classification pipeline](/assets/img/object-detection.png){: width="800" }
*Illustrative reconstruction of a caries detection pipeline using Faster R-CNN for region localisation and InceptionResNet-v2 for caries classification. Adapted from [Oral Surgery, Oral Medicine, Oral Pathology and Oral Radiology](https://www.oooojournal.net/article/S2212-4403%2822%2900862-8/abstract).*

Not all object detection architectures require a separate region proposal stage. Single-stage models such as YOLO directly predict bounding boxes and lesion classes in a single forward pass through the network [2].

While bounding boxes direct the clinician's attention towards suspicious regions, they do not precisely delineate lesion boundaries.

## Semantic Segmentation: Delineating Carious Lesions

Semantic segmentation classifies individual pixels within a radiograph, allowing the visible boundaries of a lesion to be delineated.

A commonly used architecture for this approach is U-Net, which has been applied to caries detection in bitewing radiographs [3, 4]. Named after its characteristic U-shaped structure, it consists of two complementary pathways connected by skip connections:

- **Encoder:** Through convolution and downsampling, the network reduces the spatial resolution of the feature maps while extracting increasingly complex features associated with caries.
- **Decoder:** Through upsampling, the network progressively increases spatial resolution to generate a pixel-level prediction.
- **Skip connections:** Transfer higher-resolution features directly from corresponding encoder layers to the decoder, helping preserve spatial details that might otherwise be lost during downsampling.

![U-Net architecture for semantic segmentation](/assets/img/semantic-segmentation.png){: width="800" }
*Illustrative representation of a U-Net architecture for pixel-level caries segmentation. Architecture based on [Ronneberger et al. (2015)](https://arxiv.org/abs/1505.04597).*

The predicted caries probabilities can be converted into a segmentation mask and overlaid onto the original radiograph. This provides a more detailed representation of the lesion's radiographic extent, potentially assisting clinicians in assessing its involvement of enamel and dentine.

Semantic segmentation does not explicitly distinguish between individual lesions of the same class. Architectures such as Mask R-CNN and YOLO-seg address this through instance segmentation, which combines lesion localisation with individual pixel-level masks [5, 6].

The following table summarises representative deep learning architectures explored in dental CADe research.

| Approach | Architecture | Mechanism |
| :--- | :--- | :--- |
| Object detection | Faster R-CNN [1] | Proposes candidate regions before classifying and refining bounding boxes. |
| | YOLO [2] | Predicts bounding boxes and lesion classes in a single forward pass. |
| Semantic segmentation | U-Net [3, 4] | Uses an encoder–decoder structure with skip connections to generate pixel-level masks. |
| Instance segmentation | Mask R-CNN [5] | Extends Faster R-CNN with a mask prediction branch for individual lesions. |
| | YOLO-seg [6] | Predicts lesion locations, classes and individual segmentation masks. |

## Clinical Implications of AI-Assisted Detection

The ability of CADe systems to identify subtle radiolucencies could support earlier intervention, particularly for proximal enamel lesions that may otherwise go unnoticed.

However, a randomised trial by Mertens et al. (2021) found that AI assistance improved dentists' ability to detect enamel caries but also increased the frequency of invasive treatment recommendations [7]. This highlights a potential conflict with minimally invasive dentistry: detecting more lesions does not necessarily improve patient care if it encourages premature restorative intervention.

AI-generated annotations should therefore prompt further clinical assessment rather than automatically establish the need for treatment.

## Future Directions

An interesting extension of semantic segmentation would be longitudinal caries monitoring. By comparing lesion boundaries across successive radiographs, CADe systems could help clinicians assess whether a lesion has progressed or remained stable following preventive intervention.

However, differences in radiographic angulation and exposure could create apparent changes in lesion size. Image registration and standardisation would be important to distinguish actual lesion progression from variations in image acquisition.

Future research could therefore evaluate whether AI assistance supports the long-term preservation of healthy tooth structure, rather than focusing solely on the number of lesions detected.

## References

1. Chen et al. (2022). [Detection of Proximal Caries Lesions on Bitewing Radiographs Using Deep Learning Method](https://doi.org/10.1159/000527418). *Caries Research*.

2. Bayati et al. (2025). [Advanced AI-driven detection of interproximal caries in bitewing radiographs using YOLOv8](https://www.nature.com/articles/s41598-024-84737-x). *Scientific Reports*.

3. Cantu et al. (2020). [Detecting caries lesions of different radiographic extension on bitewings using deep learning](https://pubmed.ncbi.nlm.nih.gov/32634466/). *Journal of Dentistry*.

4. Lee et al. (2021). [Deep learning for early dental caries detection in bitewing radiographs](https://www.nature.com/articles/s41598-021-96368-7). *Scientific Reports*.

5. van Nistelrooij et al. (2025). [Deep Learning-Based Algorithm for Staging Secondary Caries in Bitewings](https://pmc.ncbi.nlm.nih.gov/articles/PMC12263131/). *Caries Research*.

6. Alsolamy et al. (2025). [Automated Detection, Localization, and Severity Assessment of Proximal Dental Caries from Bitewing Radiographs Using Deep Learning](https://pmc.ncbi.nlm.nih.gov/articles/PMC11988774/). *Diagnostics*.

7. Mertens et al. (2021). [Artificial intelligence for caries detection: Randomized trial](https://pubmed.ncbi.nlm.nih.gov/34656656/). *Journal of Dentistry*.
