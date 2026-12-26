---
layout: single
title: "Research Projects"
permalink: /research/
author_profile: true
---

My research interests center on molecular and cellular mechanisms of disease, with particular emphasis on cancer biology, gene regulation, genetics and microbial biology. I use genomics and computational analysis to complement biological investigation, and aim to develop further experimental research experience. The projects below describe scientific investigations and research training, organized by biological subject. Viral genomics and virology are developing research interests. For the institutions and roles in which I gained experience, see [Appointments & Internships](/experience/).

## Cancer biology, RNA regulation and genomics

### MSc thesis: METTL3, viral mimicry and temozolomide resistance

**Accepted thesis proposal · September 2026–June 2027 (planned research period)**

*Multi-Omic Analysis and Targeted Experimental Validation of METTL3-Inhibition-Associated Viral-Mimicry Signatures in Acquired Temozolomide-Resistant Glioblastoma.*

Supervisors: Prof. Dr. Fatih Özoğul and Dr. Mediha Gürel.

The biological question is whether METTL3-associated RNA regulation is linked to antiviral-like innate immune signaling in acquired drug-resistant glioblastoma. The first phase uses public multi-omics evidence to investigate these relationships and prioritize hypotheses for targeted experimental testing. The planned approach includes independent resistance datasets, differential expression, METTL3/m6A-associated evidence and viral-mimicry pathway analysis. Targeted experimental validation is conditional on funding and resources. Ongoing thesis; no publication DOI yet. [Primary resistance dataset GSE193957](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE193957).

### Multi-cohort glioma transcriptomics and biomarker discovery

**Independent research · 2026–present**

Developing reproducible workflows using [TCGA/UCSC Xena](https://xenabrowser.net/), [CGGA](http://www.cgga.org.cn/) and [GEO](https://www.ncbi.nlm.nih.gov/geo/) datasets for biomarker exploration, cross-cohort validation, feature ranking and biological interpretation. The workflow includes machine-learning model comparison, external cohort validation, interpretable feature ranking, survival analysis and functional enrichment. The manuscript has been shared for preliminary scientific review, and the analysis is being refined in response to feedback. The work is in preparation for publication.

[Project repository](https://github.com/mkromah/gbm-multisource-biomarker-project)

### RECODE: Beyond the DNA Blueprint

**GenomeX 2026 research project · December 2026–present · In development**

Investigating whether endogenous adenosine-to-inosine (A-to-I) RNA editing can modify the predicted coding consequences of disease-associated human genetic variants. The proposed computational workflow integrates RNA-editing annotations, genetic-variant records and transcript information from resources such as [REDIportal](https://rediportal.cloud.ba.infn.it/), [ClinVar](https://www.ncbi.nlm.nih.gov/clinvar/) and [Ensembl](https://www.ensembl.org/). The project is at the research design and feasibility stage; predicted sequence changes do not establish functional rescue or clinical benefit.

[Research repository and research objectives](https://github.com/mkromah/RECODE) · [Hackathons & Competitions](/projects/)

## Microbiology, microbial genomics and antimicrobial resistance

### Genomic prediction of meropenem resistance in Klebsiella pneumoniae

**MSc research project · November 2025**

Developed a Random Forest pipeline using public [NCBI](https://www.ncbi.nlm.nih.gov/) and [BV-BRC](https://www.bv-brc.org/) genomic data. Five-fold cross-validation yielded mean F1 = 0.955 (SD 0.007). [SHAP](https://shap.readthedocs.io/) was used to investigate influential genomic features. These are internal evaluation results, not evidence of clinical deployment.

[Code, results and figures](https://github.com/mkromah/klebsiella-meropenem-amr-prediction) · [Congresses & Abstracts](/congresses/)

### Comparative genomics of histamine-producing Photobacterium

**Independent food-safety genomics research · 2026**

Investigating the distribution, evolutionary history and synteny of hdc and hdc2 histidine decarboxylase gene clusters across public genomes. Analyses include comparative genomics, ANI, phylogenomics and gene-tree/species-tree comparisons. Scientific reporting is in preparation. [Code, analysis and results](https://github.com/mkromah/photobacterium-hdc-genomics).

### Marine microbiomes and antibiotic biosynthetic pathways

Public deep-sea microbiome data and metagenomic mining for potential antibiotic biosynthetic pathways. Poster presented in 2025. [Original abstract and proceedings extract](https://doi.org/10.13140/RG.2.2.17814.61765).

## Other biological and public health research

### MalariaScope: uncertainty-aware malaria microscopy image analysis

**AI for Medicine student hackathon research prototype · 2026**

Developed a lightweight MobileNetV3-Small classifier to distinguish parasitized from uninfected cells in cropped blood microscopy images, with uncertain predictions referred for manual review. In a held-out test partition of the [NIH/NLM cell-image dataset](https://lhncbc.nlm.nih.gov/LHC-research/LHC-projects/image-processing/malaria-datasheet.html) (3,805 images from 31 patients), cell-level sensitivity was 95.94%, specificity 96.62% and AUROC 0.9919; the review policy referred 21.60% of images. This is a research prototype, not a clinically validated malaria diagnostic system.

[Research code](https://github.com/mkromah/MalariaScope) · [Evaluation and limitations](https://github.com/mkromah/MalariaScope/blob/main/docs/RESULTS.md) · [Hackathon project](/projects/)

### Ecological and environmental research

Undergraduate research at the [Centre for Functional Ecology](https://cfe.uc.pt/), [University of Coimbra](https://www.uc.pt/en/), investigating land-use impacts on biodiversity and plant communities through field sampling and ecological data analysis.

### Public health genomics

My published scientific writing explores multi-species genomic resources for disease surveillance, sustainable development and natural heritage protection in Liberia. [Published journal article](https://journals.imist.ma/index.php/afrigenomics/article/view/5379).

## Collaborative gene–environment research

### Synthetic multi-modal exposome–genome–phenotype datasets

**5th BioHackathon Germany · 7–11 December 2026 · Collaborative project**

Explored how synthetic population-genetic data and simulated residential histories can be integrated with environmental exposures to support gene–environment research. My contributions included reviewing genomic simulation resources, building a baseline forward population-genetic simulation using [SLiM](https://messerlab.org/slim/), assessing population structure and testing sensitivity to geographic dispersal assumptions. The simulation work supports the team's FAIR synthetic data objectives. Further team integration and publication status remain to be confirmed.

[Official project description](https://www.denbi.de/de-nbi-events/2140-5th-biohackathon-germany-synthetic-multi-modal-exposome-genome-phenotype-datasets-for-fair-gene-environment-research) · [Hackathon participation](/projects/)

## Research training and applied genomics projects

### Clinical whole-genome sequencing: CFTR variant analysis
[HackBio](https://www.thehackbio.com/) training project · April 2025

Sequencing quality control, [BWA](https://github.com/lh3/bwa)/[SAMtools](https://www.htslib.org/)-based processing, variant annotation with [ClinVar](https://www.ncbi.nlm.nih.gov/clinvar/), and structured interpretation of a cystic fibrosis training case. This was an educational case study, not clinical diagnosis. [HackBio project repository](https://github.com/mkromah/HackBio-Bioinformatics-Intership).

### Staphylococcus aureus RNA-seq in periprosthetic joint infections
[HackBio](https://www.thehackbio.com/) project · March 2025

A differential expression workflow using [FastQC](https://www.bioinformatics.babraham.ac.uk/projects/fastqc/), [fastp](https://github.com/OpenGene/fastp), [HISAT2](https://daehwankimlab.github.io/hisat2/), feature quantification, [DESeq2](https://bioconductor.org/packages/DESeq2/) and GO/KEGG pathway analysis. [HackBio project repository](https://github.com/mkromah/HackBio-Bioinformatics-Intership).

### [HackBio](https://www.thehackbio.com/) BioCoding and data visualization
2025 onward · Project-based learning in sequence processing, Python/R programming, genomic data visualization and reproducible documentation.

### Mosquito species classification for vector surveillance

June–October 2023 · Independent challenge

Computer vision and machine learning for mosquito detection and species classification, with potential applications in vector surveillance. [Code repository](https://github.com/mkromah/AICrowd-Mosquito).

See [Publications](/publications/), [Congresses & Abstracts](/congresses/), [Hackathons & Competitions](/projects/) and [Appointments & Internships](/experience/) for related work.
