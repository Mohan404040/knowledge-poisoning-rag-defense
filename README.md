# SecRAG | Cybersecurity RAG Knowledge-Poisoning Research

<div align="center">

<a href="https://github.com/Mohan404040"><img src="https://github.com/Mohan404040.png?size=110" width="95" alt="Mohan V S GitHub profile avatar" /></a>

**Mohan V S** · AI & Robotics · Dayananda Sagar University, Bengaluru

[![Typing SVG](https://readme-typing-svg.demolab.com?font=Inter&size=19&duration=3400&pause=1000&color=2F81F7&center=true&vCenter=true&width=730&lines=Trustworthy%20AI%20%2B%20Cybersecurity;RAG%20Poisoning%20and%20Action%20Graph%20Defences)](https://git.io/typing-svg)

[GitHub](https://github.com/Mohan404040) · [LinkedIn](https://www.linkedin.com/in/mohan077/) · [Portfolio](https://mohan-v-s-aiml-portfolio.lovable.app/)

</div>

---

 ![Python](https://img.shields.io/badge/Python-Research_Toolkit-3776AB?logo=python&logoColor=white) ![Focus](https://img.shields.io/badge/Focus-AI%2FML-4C78A8) ![Security](https://img.shields.io/badge/Research-RAG_Security-C0392B)

## Research question
How can poisoned retrieval documents alter vulnerability-remediation guidance, and can **action-graph completeness** help identify unsafe or incomplete advice? SecRAG studies retrieval-time attacks using CVE-grounded cybersecurity tasks.

## What this version contains
This repository archives an **earlier experimental SecRAG submission/code variant**, with a multi-layer trust-scoring approach. It must not be confused with the later four-layer paper-evaluation configuration.

- CVE-grounded remediation records and a RAG retrieval pipeline.
- Poisoned-document generation, embedding analysis, and adaptive attacker experiments.
- Defense scoring, action extraction, and case studies.
- Source code in [`SecRAG_Submission/`](SecRAG_Submission/), with an [implementation guide](SecRAG_Submission/README.md).

## Reported results for this archived variant
The original repository documentation reports a reduction in mean attack success from **78.4% to 13.0%**, with attack-detection **F1 = 0.89**. These are **variant-specific archived claims** and are *not interchangeable* with results from the separate later four-layer study.

## Reproducibility
Start with the [implementation README](SecRAG_Submission/README.md) to review dependencies, experiment scripts and expected inputs. Some generation and scoring flows require external model services/credentials; do not commit credentials or API keys.

## Research context
The later cybersecurity RAG study examined **80 CVEs and 880 documents across four embedding models** and reported a four-layer defence evaluation (precision 100%, recall 25.2%, F1 40.3%). Its experiment versions and definitions should be kept separate from this archived branch of SecRAG.

## Credit and status
**Mohan V S** · AI & Robotics, Dayananda Sagar University. Collaborative research; retain the manuscript's official co-author list when citing it. Publication status and final results should be checked against the corresponding manuscript version.

[GitHub](https://github.com/Mohan404040) · [LinkedIn](https://www.linkedin.com/in/mohan077/) · [Portfolio](https://mohan-v-s-aiml-portfolio.lovable.app/)
