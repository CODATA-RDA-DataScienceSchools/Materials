# SoRDS Trieste 2026: course materials

Materials from the **CODATA-RDA School of Research Data Science (SoRDS)**, held at ICTP in Trieste, Italy, from 9 to 20 November 2026.

## Contents

* [Before you start](#before-you-start)
* [Index by session](#index-by-session)
  * [1. Open and responsible research](#1-open-and-responsible-research)
  * [2. The AI landscape](#2-the-ai-landscape)
  * [3. Unix environment and AI tools](#3-unix-environment-and-ai-tools)
  * [4. AI coding tools](#4-ai-coding-tools)
  * [5. Computational infrastructure](#5-computational-infrastructure)
  * [6. Research data management (RDM) lab](#6-research-data-management-rdm-lab)
  * [7. CDIF metadata](#7-cdif-metadata)
  * [8. FAIR Implementation Profiles](#8-fair-implementation-profiles)
  * [9. Applied AI for research](#9-applied-ai-for-research)
  * [10. Artificial neural networks](#10-artificial-neural-networks)
  * [11. Predatory journals](#11-predatory-journals)
  * [12. IoT and urban data](#12-iot-and-urban-data)
* [Sessions without materials here](#sessions-without-materials-here)
* [Licences and credits](#licences-and-credits)

## Before you start

* **HTML files:** GitHub shows their code, not the page. Open the file here, choose **Download raw file**, then open the downloaded file in your browser. In the slides, use the arrow keys to move.
* **PowerPoint, Word and Excel files:** download them in the same way.
* **All the files at once:** [download the whole repository](https://github.com/CODATA-RDA-DataScienceSchools/Materials/archive/refs/heads/master.zip) (a large file with the materials of every school), then open `docs/DataTrieste2026`.
* **The school's servers are closed.** The AI model, the key page, the cluster and every `ai2-lab.ncc.unesp.br` address in the materials were only for the school. **Do not run the setup commands that use that address.** For the AI exercises, set up your tool with a model that you can access, and follow its terms of use.
* **Never put passwords, keys or personal data in a prompt or in a repository.** Text such as `YOUR-KEY` in the materials only shows where a key goes. It is not a real key.

## Index by session

### 1. Open and responsible research

Louise Bezuidenhout. 9 and 13 November.

| Material | Format |
|---|---|
| [Open and responsible research: slides](OpenAndResponsibleResearch/Trieste_2026_ORR.pptx) | PowerPoint |
| [Exercise: barriers to open research](OpenAndResponsibleResearch/Open_Science_Exercise_1.docx) | Word |
| [Ethics exercises](OpenAndResponsibleResearch/Ethics_Exercises.pptx) | PowerPoint |

### 2. The AI landscape

Hugh Shanahan. 9 November. The history of AI, machine learning, neural networks, generative AI and large language models.

| Material | Format |
|---|---|
| [The AI landscape: slides](AILandscape/AILandscape.pptx) | PowerPoint |

### 3. Unix environment and AI tools

Hugh Shanahan and Raphael Cobe. 10 November. Connect an AI coding tool, and check the commands it proposes before you allow them. The Unix shell part used the Software Carpentry lesson [The Unix Shell](https://swcarpentry.github.io/shell-novice/).

| Material | Format |
|---|---|
| [Unix environment and AI tools: slides](UnixAndAITools/unix-and-ai-tools-slides.html) | HTML |

### 4. AI coding tools

Raphael Cobe, with help from Hugh Shanahan. 11 November. Save your work with git, then build a web presentation with an AI coding tool.

| Material | Format |
|---|---|
| [AI coding tools: slides](AICodingTools/ai-coding-tools-slides.html) | HTML |
| [Keep your work in sync with Codeberg](AICodingTools/codeberg-at-home.md): a guide to follow at home, not tested from start to finish on a Codeberg account | Markdown |

### 5. Computational infrastructure

Rob Quick (remote) and Raphael Cobe. 11 and 12 November. Computing clusters and running jobs on them. The login steps in the slides no longer work.

| Material | Format |
|---|---|
| [Computational infrastructure and AI resources: slides](ComputationalInfrastructure/computational-infrastructure-slides.html) | HTML |

### 6. Research data management (RDM) lab

Shaily Gandhi. 12 November. Find the data behind a published paper, first without an AI tool and then with one. Two of the three papers were later **retracted**, and that is part of the exercise.

| Material | Format |
|---|---|
| [RDM lab: slides](RDMLab/RDM_Lab_slides.pptx) | PowerPoint |
| [Templates for the group work](RDMLab/RDM_Lab_breakout_group_slides.pptx) | PowerPoint |

The papers are not copied here. Read them on the publishers' sites, where you may need a subscription:

* Hahn et al. (2017), *Ocean Science*, open access: [10.5194/os-13-551-2017](https://doi.org/10.5194/os-13-551-2017)
* Resplandy et al. (2018), *Nature*, retracted in 2019: [10.1038/s41586-018-0651-8](https://doi.org/10.1038/s41586-018-0651-8)
* Wolfe-Simon et al. (2010), *Science*, retracted in 2025: [10.1126/science.1197258](https://doi.org/10.1126/science.1197258)

### 7. CDIF metadata

Nina Grau, CODATA. 16 November. Metadata and the Cross-Domain Interoperability Framework (CDIF), with quizzes and exercises. See also the [CDIF book](https://cdif.codata.org).

| Material | Format |
|---|---|
| [From FAIR to combinable and meaningful data: the CDIF contribution](CDIF/CDIF_presentation.pdf). Slides with the exercises, some with answers. CC BY 4.0. To cite them, use [10.5281/zenodo.24346747](https://doi.org/10.5281/zenodo.24346747) | PDF |

### 8. FAIR Implementation Profiles

Dario Bijker, GO FAIR Foundation. 13 November.

| Material | Format |
|---|---|
| [FAIR Implementation Profile (FIP) training: slides](FIP/FIP_training_slides.pdf). CC BY 4.0. To cite them, use [10.5281/zenodo.24183811](https://doi.org/10.5281/zenodo.24183811) | PDF |

### 9. Applied AI for research

Ekpe Okorafor. 17 November. Foundation models, retrieval augmented generation (RAG) and AI agents. **The lab needs the `ralab` software and the school's servers, so you cannot run it from these files alone.** You can still use the lecture, the templates and the scoring sheet.

| Material | Format |
|---|---|
| [Lecture slides](AppliedAIForResearch/Applied_AI_for_Research_Lecture.pdf) | PDF |
| S1. Participant workbook | [Markdown](AppliedAIForResearch/StudentPackage/S1_Participant_Workbook.md), [Word](AppliedAIForResearch/StudentPackage/S1_Participant_Workbook.docx) |
| S2. Quick reference card | [Markdown](AppliedAIForResearch/StudentPackage/S2_Quick_Reference_Card.md), [Word](AppliedAIForResearch/StudentPackage/S2_Quick_Reference_Card.docx) |
| S3. Trust Lens scoring sheet | [Excel](AppliedAIForResearch/StudentPackage/S3_Trust_Lens_Scoring_Sheet.xlsx) |
| S4. Templates | [Markdown](AppliedAIForResearch/StudentPackage/S4_Templates.md), [Word](AppliedAIForResearch/StudentPackage/S4_Templates.docx) |
| S5. Corpus and data guide | [Markdown](AppliedAIForResearch/StudentPackage/S5_Corpus_and_Data_Guide.md), [Word](AppliedAIForResearch/StudentPackage/S5_Corpus_and_Data_Guide.docx) |

### 10. Artificial neural networks

Serafina Di Gioia (overview, 17 November) and Raphael Cobe (practical sessions, 18 November). Start with the overview, then install the software and follow the slides with the practice sheet.

| Step | Material | Format |
|---|---|---|
| 1 | [Overview of neural networks: slides](ArtificialNeuralNetworks/ANN_overview.pdf) | PDF |
| 2 | [Install conda and Orange](ArtificialNeuralNetworks/install-conda-and-orange.html). The school's extra Orange widget for text embeddings is not available. | HTML |
| 3 | [Practical session: slides](ArtificialNeuralNetworks/ann-hands-on-slides.html) | HTML |
| 4 | [Orange practice sheet](ArtificialNeuralNetworks/orange-practice-sheet.html) | HTML |
| 5 | [From Orange to Python: worksheet](ArtificialNeuralNetworks/python-worksheet.html). The setup lines and the key page no longer work. | HTML |

Data files, in [`ArtificialNeuralNetworks/data`](ArtificialNeuralNetworks/data):

| Files | Used for |
|---|---|
| [study-hours.tab](ArtificialNeuralNetworks/data/study-hours.tab), [pass-fail.tab](ArtificialNeuralNetworks/data/pass-fail.tab), [rings.tab](ArtificialNeuralNetworks/data/rings.tab), [curve-12.tab](ArtificialNeuralNetworks/data/curve-12.tab), [curve-150.tab](ArtificialNeuralNetworks/data/curve-150.tab), [curve-test.tab](ArtificialNeuralNetworks/data/curve-test.tab) | Orange exercises |
| [book-text.tab](ArtificialNeuralNetworks/data/book-text.tab), [book-embeddings.tab](ArtificialNeuralNetworks/data/book-embeddings.tab) | Optional exercise on text embeddings. The embeddings are already calculated. |
| [wine-train.csv](ArtificialNeuralNetworks/data/wine-train.csv), [wine-test.csv](ArtificialNeuralNetworks/data/wine-test.csv) | Wine exercise. Open the test file only when the slides tell you to. |

### 11. Predatory journals

Andy Nobes. 12 November. Open access publishing, choosing a suitable journal and avoiding predatory publishers. The presentation is on Andy's website and is not copied here.

| Material | Format |
|---|---|
| [Choosing journals. Publishing wisely.](https://www.andynobes.co.uk/oapj/) | Website |
| [Committee on Publication Ethics (COPE)](https://publicationethics.org/) | Website |
| [Retraction Watch](https://retractionwatch.com/) | Website |

### 12. IoT and urban data

Advanced workshop, 19 and 20 November. Materials by Ekpe Okorafor. Taught with Clement Onime and Raphael Cobe. The files may show other dates. To run the labs on your own computer or on Google Colab, follow [Running the labs](IoTAndUrbanData/running-the-labs.md).

| Day | Material | Format |
|---|---|---|
| 1 | [From IoT observations to research data: slides](IoTAndUrbanData/Day1/CODATA26_Day1_Slides_v1.3.pdf) | PDF |
| 1 | [Student workbook](IoTAndUrbanData/Day1/CODATA26_Day1_Student_Workbook_v1.0.pdf) | PDF |
| 1 | [Lab package: notebooks L1 to L4, code and data](IoTAndUrbanData/Day1/CODATA26_Day1_Student_v1.0.2-colab.zip) | ZIP |
| 2 | [Urban geospatial data and reproducibility: slides](IoTAndUrbanData/Day2/CODATA26_Day2_Slides_FALLBACK_v1.1.pdf) | PDF |
| 2 | [Student workbook](IoTAndUrbanData/Day2/CODATA26_Day2_Student_Workbook_v1.0.1.pdf) | PDF |
| 2 | [Lab package: notebooks L5 to L8, code and data, plus the Day 1 labs](IoTAndUrbanData/Day2/CODATA26_Day2_Student_v1.0.2-colab.zip) | ZIP |

* **Day 2 uses invented data.** Its results do not describe Linz or any other real place.
* **On Google Colab,** the first cell of each notebook downloads the course files from the school's Google Drive.
* **Day 1 data:** ICTP IoT Network, Accra-Legon, Ghana. Used with permission under the ICTP / UNESCO Fair Data Use Policy, not CC BY. Keep this statement on any figure you make with the data.
* **Licence notes in the packages:** some files in the packages were written before the school and say that the licence is not in effect yet. The teachers agreed to publish the school's materials under CC BY. The notes about data and other third party content still apply.

## Sessions without materials here

* **Research data management:** Federica Bazzocchi and Mariarita De Luca. 10 and 11 November. This is a different session from the [RDM lab](#6-research-data-management-rdm-lab).

## Licences and credits

The teachers agreed to publish their materials under a Creative Commons Attribution (CC BY) licence. The [general licence](../../LICENSE.md) of this repository is CC BY 3.0. If a file or this page gives another version, such as CC BY 4.0, use that one. Third party content, such as images, logos, papers and data, keeps its own terms. Please credit the authors named for each session.

* The Unix Shell lesson: Software Carpentry and The Carpentries, CC BY 4.0.
* RDM lab slides: edited for this repository. The speaker notes, a review comment and a slide for the teachers were removed.
* CDIF slides: Nina Grau, CC BY 4.0. Adapted from original material by S. Venkataraman and NASA TOPS 101.
* Wine files: adapted for the exercise from the UCI Wine Quality data, Cortez and colleagues (2009), CC BY 4.0.
* HTML slides: made with Reveal.js (MIT licence), with the fonts Space Grotesk and Inter (SIL Open Font Licence).
