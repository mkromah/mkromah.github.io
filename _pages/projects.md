---
layout: single
title: "Hackathons & Competitions"
permalink: /projects/
author_profile: true
redirect_from:
  - /hackathons/
---

A record of collaborative scientific challenges, competitions and interdisciplinary innovation. My research and training projects are listed separately under [Research Projects](/research/).

## Hackathons

### [AI for Medicine: A Global Student Hackathon on the Future of Care](https://ai-for-medicine.devpost.com/) — 2026

Online international student hackathon hosted by the Open Health AI Collective. The challenge focuses on evidence-based AI applications that address healthcare needs, with an emphasis on evaluation, reproducibility, clinical relevance and transparent limitations.

**Project: [MalariaScope — AI-assisted malaria blood-cell classification with uncertainty-aware review](https://github.com/mkromah/MalariaScope).**

Developed a research prototype to classify cropped microscopy images of individual blood cells as parasitized or uninfected and refer uncertain predictions for manual review. The project combines malaria parasitology, microscopy and applied machine learning to explore research approaches relevant to resource-limited laboratory settings.

Using the [NIH/NLM malaria cell image dataset](https://lhncbc.nlm.nih.gov/LHC-research/LHC-projects/image-processing/malaria-datasheet.html), I evaluated a lightweight MobileNetV3-Small model against a logistic regression baseline, with patient-level separation of training, validation and test data. On 3,805 held-out cell images from 31 patients, the classifier achieved 95.94% sensitivity, 96.62% specificity and AUROC 0.9919. The uncertainty policy referred 21.60% of test images for manual review.

**Research prototype only:** These are cell-level results, not patient-level diagnostic performance. The model has not been clinically validated and cannot rule out malaria.

[Live demo](https://malariascope-mkromah.streamlit.app/) · [GitHub repository](https://github.com/mkromah/MalariaScope) · [Evaluation and limitations](https://github.com/mkromah/MalariaScope/blob/main/docs/RESULTS.md) · [Hackathon website](https://ai-for-medicine.devpost.com/)

### [BioHackathon Germany 2026](https://www.fz-juelich.de/en/ibg/ibg-5/news/5th-biohackathon-germany)
Project: *Synthetic Multi-Modal Exposome–Genome–Phenotype Datasets for FAIR Gene–Environment Research.*

Team participant in a collaborative project exploring synthetic data resources for benchmarking gene–environment research methods.

### [Nadir Hackathon II — RareBoost](https://rareboost.ibg.edu.tr/nadir-hackathon-ii-were-competing-for-rare-solutions/) — February 2026
[Izmir Biomedicine and Genome Center](https://www.ibg.edu.tr/), İzmir, Türkiye · Participant

Organized by the RareBoost ERA-Chair project in connection with Rare Diseases Day, the hackathon focused on decoding rare genetic and undiagnosed diseases through team-based, evidence-informed diagnostic problem-solving. The challenge asked participants to develop diagnostic reasoning approaches for complex cases and present their findings, strengthening understanding of rare disease recognition, genetic testing and multidisciplinary collaboration.

[Official event information](https://rareboost.ibg.edu.tr/nadir-hackathon-ii-were-competing-for-rare-solutions/).

## Competitions and game jams

### [TerraBiome](https://mkromah.itch.io/terrabiome) — [SOILSCAPE Game Jam 2026](https://soilscape.eu/2026/09/02/from-soil-to-games-creativity-takes-root-in-soilscape-hackathons/)
Solo browser-based educational game exploring underground biodiversity and soil biology. Theme: UNDERGROUND — Design the Invisible.

[Play TerraBiome](https://mkromah.itch.io/terrabiome)

### [AIcrowd MosquitoAlert species classification](https://github.com/mkromah/AICrowd-Mosquito)
June–October 2023 · Independent challenge

Computer vision and machine learning for mosquito detection and species classification, with potential applications in vector surveillance. [Code repository](https://github.com/mkromah/AICrowd-Mosquito).

## Codeathons — shortlisting

### [ASBCB Omics Codeathon](https://www.asbcb.org/) — 2026
Shortlisted prospective participant; invited to orientation and pre-codeathon brainstorming. Final participation not claimed.

## Open-source work

[Explore my GitHub repositories](https://github.com/mkromah).
