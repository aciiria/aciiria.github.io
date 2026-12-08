---
title: Laser-Activated Irrigation Techniques in Root Canal Treatment
date: 2026-10-18 12:00:00 +0800
categories: [Research]
description: Exploring Photon-Induced Photoacoustic Streaming (PIPS), and Shock Wave-Enhanced Emission Photoacoustic Streaming (SWEEPS).
thumbnail: /assets/img/thumbnails/pips-sweeps.png
---

When I first learnt about root canal treatment, I assumed the hardest part was shaping the narrow canals with tiny files before sealing them up. I was surprised to discover that even after instrumentation, large portions of the root canal walls can remain untouched, making thorough disinfection difficult. During my internship, seeing cases that required specialist referrals made me curious about what makes certain root canal treatments so challenging. This led me to explore **Photon-Induced Photoacoustic Streaming (PIPS)** and **Shock Wave-Enhanced Emission Photoacoustic Streaming (SWEEPS)**, two laser-activated irrigation techniques designed to help cleaning solutions reach areas that conventional syringe irrigation struggles to access.

## When Root Canal Treatment is Required
Inside every tooth is a hollow space containing the dental pulp, a soft tissue composed of nerves, blood vessels and connective tissue. When deep dental decay, cracks or trauma damage the pulp, it can become inflamed or infected. As the pulp is enclosed within rigid dentinal walls, inflammation can increase tissue pressure and compromise its blood supply. The aim of root canal treatment is to preserve the tooth by removing damaged or infected pulp tissue, disinfecting the root canal system and sealing it against reinfection.

## What Makes Root Canal Cleaning Difficult
<div style="float: right; width: 250px; max-width: 40%; margin: 0 0 10px 20px; text-align: center;" markdown="1">

![Root Canal Anatomy](/assets/img/rootcanalanatomy.png){: width="220" }
*Root canal anatomy. Adapted from [AAE](https://www.aae.org/patients/root-canal-treatment/what-is-a-root-canal/root-canal-explained/).*

</div>

The internal anatomy of a tooth is much more complicated than a smooth, straight cone. Root canals contain:

- **Lateral canals:** small branches extending from the main canal
- **Isthmuses:** narrow webs connecting the two canals
- **Apical deltas:** networks of small canal branches near the root tip

<div style="clear: both;"></div>

Because endodontic files cannot easily access these anatomical irregularities, thorough cleaning also relies on chemical irrigants. Sodium hypochlorite (NaOCl) dissolves organic tissue and has antimicrobial properties, while ethylenediaminetetraacetic acid (EDTA) helps remove the inorganic component of the smear layer formed during instrumentation.

<div style="display: flex; align-items: center; gap: 25px; flex-wrap: wrap;">

<div style="flex: 0 1 190px; text-align: center;" markdown="1">

![Apical Vapour Lock](/assets/img/apical%20vapour%20lock.png){: width="190" }
*Apical vapour lock. Adapted from [Darcey et al. (2016)](https://www.researchgate.net/figure/The-dead-zone-there-is-no-exchange-of-irrigants-1-2-mm-beyond-the-irrigating-syringe_fig4_298069553).*

</div>

<div style="flex: 1 1 250px;" markdown="1">

However, this does not guarantee that irrigants reach every part of the canal. Due to the closed-ended nature of the root canal system, air can become trapped near the root tip, restricting irrigant penetration and exchange in the apical region. This phenomenon is known as **apical vapour lock**.

</div>

</div>

## The Evolution of Root Canal Irrigation

To overcome these limitations, various irrigation techniques have been developed over time, progressing from conventional syringe irrigation to more advanced methods of irrigant activation.

<style>
.irrigation-timeline {
  margin: 1.2rem 0;
  padding-left: 1.1rem;
  border-left: 1px solid #94a3b8;
}

.irrigation-timeline details {
  position: relative;
  margin: 0 0 0.85rem;
  padding: 0;
  border: none;
  border-radius: 0;
  background: transparent;
}

.irrigation-timeline details:last-child {
  margin-bottom: 0;
}

/* Timeline dots */
.irrigation-timeline details::before {
  content: "";
  position: absolute;
  left: calc(-1.1rem - 4.5px);
  top: 0.35rem;
  width: 8px;
  height: 8px;
  border-radius: 50%;
  background: #94a3b8;
}

/* Clickable heading */
.irrigation-timeline summary {
  position: relative;
  display: block;
  list-style: none;
  cursor: pointer;
  padding: 0 1.8rem 0 0;
  margin: 0;
  line-height: 1.4;
}

/* Hide default dropdown arrow */
.irrigation-timeline summary::-webkit-details-marker {
  display: none;
}

.irrigation-timeline summary::marker {
  content: "";
}

/* Custom chevron on the right */
.irrigation-timeline summary::after {
  content: "";
  position: absolute;
  right: 0.3rem;
  top: 50%;
  width: 7px;
  height: 7px;
  border-right: 1.5px solid currentColor;
  border-bottom: 1.5px solid currentColor;
  transform: translateY(-65%) rotate(45deg);
  transition: transform 0.2s ease;
  opacity: 0.6;
}

/* Rotate arrow when expanded */
.irrigation-timeline details[open] > summary::after {
  transform: translateY(-25%) rotate(225deg);
}

/* Date */
.irrigation-timeline .era {
  display: block;
  font-size: 0.75rem;
  font-weight: 600;
  color: var(--text-muted-color, #888);
  margin: 0;
}

/* Technique name */
.irrigation-timeline summary strong {
  display: block;
  font-size: 0.95rem;
  line-height: 1.4;
  margin: 0.05rem 0;
}

/* Mechanism subtitle */
.irrigation-timeline .mechanism {
  display: block;
  font-size: 0.8rem;
  color: var(--text-muted-color, #888);
  margin: 0;
}

/* Expanded description */
.irrigation-timeline details p {
  margin: 0.3rem 1.5rem 0 0;
  padding: 0;
  font-size: 0.9rem;
  line-height: 1.55;
}

/* Highlight PIPS and SWEEPS */
.irrigation-timeline .featured {
  border: none;
}

.irrigation-timeline .featured::before {
  background: #dc95a0;
}

.irrigation-timeline .featured .era {
  color: #dc95a0;
}
</style>

<div class="irrigation-timeline">

  <details>
    <summary>
      <span class="era">Conventional approach</span>
      <strong>Syringe and Needle Irrigation</strong>
    </summary>
    <p>A syringe delivers irrigant directly into the root
    canal. Fluid exchange is limited by needle position,
    canal geometry and trapped gas.</p>
  </details>

  <details>
    <summary>
      <span class="era">1957–1980s</span>
      <strong>Ultrasonic Irrigation</strong>
    </summary>
    <p>An oscillating instrument transfers mechanical
    energy to the irrigant, producing acoustic streaming
    and, under certain conditions, cavitation.</p>
  </details>

  <details>
    <summary>
      <span class="era">1980s onward</span>
      <strong>Sonic Irrigation</strong>
    </summary>
    <p>A vibrating tip agitates the irrigant at lower
    frequencies than ultrasonic devices, encouraging
    fluid movement and exchange.</p>
  </details>

  <details>
    <summary>
      <span class="era">2007</span>
      <strong>Apical Negative Pressure</strong>
    </summary>
    <p>Systems such as EndoVac draw irrigant towards
    the root apex using negative pressure rather than
    pushing it towards the apex.</p>
  </details>

  <details>
    <summary>
      <span class="era">Late 2000s</span>
      <strong>Laser-Activated Irrigation (LAI)</strong>
    </summary>
    <p>Laser pulses are absorbed by the irrigant,
    generating vapour bubbles whose expansion and
    collapse produce fluid movement.</p>
  </details>

  <details class="featured" open>
    <summary>
      <span class="era">Early 2010s</span>
      <strong>Photon-Induced Photoacoustic Streaming (PIPS)</strong>
    </summary>
    <p>Short, low-energy laser pulses activate irrigant
    from the pulp chamber without requiring the laser
    tip to enter deeply into individual canals.</p>
  </details>

  <details class="featured" open>
    <summary>
      <span class="era">2017–2018</span>
      <strong>Shock Wave-Enhanced Emission
      Photoacoustic Streaming (SWEEPS)</strong>
    </summary>
    <p>A precisely timed second laser pulse accelerates
    the collapse of the first cavitation bubble,
    enhancing pressure wave generation in confined
    spaces.</p>
  </details>

</div>

## Photon-Induced Photoacoustic Streaming (PIPS)

Unlike conventional irrigation, PIPS uses laser energy to move the irrigant throughout the root canal system. It uses an erbium-doped yttrium aluminium garnet (Er:YAG) laser, which emits infrared light at a wavelength of 2940 nm that is strongly absorbed by water and water-based irrigants like NaOCl. Very short, low-energy pulses, typically 50 μs and 20 mJ, allow the laser to activate the irrigant rather than directly ablate dentine.

The mechanism behind PIPS can be broken down into four stages:
1. **Absorption:** The irrigant absorbs a short pulse of laser energy, causing rapid localised heating and vapourisation of the liquid.
2. **Expansion:** A vapour bubble forms and rapidly expands, displacing the surrounding irrigant.
3. **Collapse:** As the bubble loses energy, it contracts and collapses, generating pressure waves and further fluid movement.
4. **Streaming:** Repeated cycles of bubble expansion and collapse produce photoacoustic streaming, creating shear forces along the canal walls that help dislodge debris and bacterial biofilm.

![PIPS mechanism](/assets/img/PIPS.png){: width="500" }
*The four stages of cavitation and photoacoustic streaming in PIPS. Adapted from [Ivanusic et al. (2019), Fig. 3](https://bemedico.be/wp-content/uploads/2022/04/01_10_ivanusic_laha.pdf#page=2).*


The laser tip can remain in the pulp chamber rather than being inserted deep into the root canal. As energy is transferred through the irrigant itself, fluid movement can extend beyond the immediate vicinity of the laser tip, potentially reaching areas that mechanical instruments cannot access.


## Shock Wave-Enhanced Emission Photoacoustic Streaming (SWEEPS) 

Although PIPS generates fluid movement throughout the root canal system, the confined geometry of narrow canals restricts the displacement of the surrounding irrigant, slowing bubble collapse and limiting shock wave generation.

SWEEPS was developed to overcome this limitation by delivering synchronised **pairs** of ultrashort Er:YAG laser pulses instead of individual pulses. The second pulse is delivered towards the final phase of the first cavitation bubble's collapse. As the second bubble expands, it exerts additional pressure on the collapsing first bubble, accelerating its collapse and promoting shock wave generation. These pressure disturbances can also induce the collapse of smaller secondary bubbles throughout the irrigant.

![PIPS and SWEEPS](/assets/img/PIPSandSWEEPS.png){: width="700" }
*Comparison of cavitation dynamics and laser pulse timing in PIPS and SWEEPS. Adapted from [Ivanusic et al. (2019), Fig. 3](https://bemedico.be/wp-content/uploads/2022/04/01_10_ivanusic_laha.pdf#page=2).*

The interval between the two laser pulses, known as the **interpulse delay**, is critical to the effectiveness of SWEEPS. If the second pulse is delivered too early or too late, it may not effectively accelerate the collapse of the first bubble.

## How Effective Is Laser-Activated Irrigation?

A study by Rödig et al. (2023) found that SWEEPS removed significantly more hard-tissue debris than conventional irrigation in extracted molars containing isthmuses. However, none of the isthmuses were completely clean. [3]

Similarly, a clinical trial by Mandras et al. (2020) found that PIPS reduced bacterial counts, although its improvement over conventional irrigation was not statistically significant. [4]

While these findings are promising, improved debris removal does not necessarily translate into better long-term clinical outcomes. Equipment costs, additional training and the potential risk of irrigant extrusion beyond the root apex must also be considered.

## Clinical Significance and Future Directions

One of the most promising applications of PIPS and SWEEPS is in minimally invasive endodontics. Conventionally, canals may need to be widened to facilitate irrigant delivery, but this comes at the expense of removing healthy dentine. If laser activation can achieve sufficient cleaning in narrower canals, it may allow dentists to preserve more of the natural tooth structure.

Another area worth exploring is whether laser activation could achieve effective disinfection using lower concentrations of sodium hypochlorite, reducing potential damage to surrounding tissues if the irrigant escapes beyond the root apex. The development of laser systems that automatically adjust pulse timing in response to different canal anatomies could also make irrigation more consistent and predictable.

However, the ability to remove more debris in a laboratory setting is not enough to justify widespread clinical adoption. The next step is to establish whether these techniques can reduce persistent infections, the need for retreatment and, ultimately, the number of teeth lost following root canal treatment.

## References

1. American Association of Endodontists. [Treatment Standards: Executive Summary and White Paper](https://www.aae.org/specialty/wp-content/uploads/sites/2/2018/04/TreatmentStandards_WhitePaper_v1.pdf).

2. Ivanusic, T., Lukac, M., Lukac, N. and Jezersek, M. (2019). [SSP/SWEEPS Endodontics with the SkyPulse Er:YAG Dental Laser](https://bemedico.be/wp-content/uploads/2022/04/01_10_ivanusic_laha.pdf). *Journal of the Laser and Health Academy*, 2019(1), pp. 1–10.

3. Rödig, T. et al. (2023). [Effect of preparation size on the removal of accumulated hard-tissue debris from the mesial root canal system of mandibular molars using SWEEPS technology](https://doi.org/10.1007/s00784-023-04862-1). *Clinical Oral Investigations*, 27, pp. 2787–2796.

4. Mandras, N. et al. (2020). [Influence of Photon-Induced Photoacoustic Streaming (PIPS) on Root Canal Disinfection and Post-Operative Pain: A Randomized Clinical Trial](https://doi.org/10.3390/jcm9123915). *Journal of Clinical Medicine*, 9(12), 3915.