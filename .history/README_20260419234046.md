# Comparative Analysis of Post-Quantum Cryptography Algorithms

This repository contains my individual cybersecurity research project and manuscript:

**Comparative Analysis of PQC Algorithms (Kyber, Dilithium, SPHINCS+)**

## Student Identity

- **Student Name:** Muhammad Junaid
- **Roll Number:** BITF22M035
- **Institution:** Punjab University College of Information Technology (PUCIT)
- **University:** University of the Punjab, Lahore, Pakistan
- **Project Type:** Individual Research Project
- **Course Domain:** Cybersecurity

## Research Identity Statement

This work is submitted as an individual academic project by Muhammad Junaid (BITF22M035). The manuscript, literature synthesis, comparison tables, and proposed framework in this repository are prepared for coursework and educational research purposes.

## Project Title

**Comparative Analysis of Post-Quantum Cryptography (PQC) Algorithms: Kyber, Dilithium, and SPHINCS+ for Cybersecurity Deployment**

## Research Focus

The project evaluates and compares:

- **Kyber** for key encapsulation
- **Dilithium** for digital signatures
- **SPHINCS+** as a stateless hash-based signature scheme

It integrates findings from 14 recent source papers (2023-2026) and proposes a practical continuation model for deployment decision-making.

## Core Contributions in This Repository

- Structured literature review across all 14 required papers
- Comparative analysis of security and deployment tradeoffs
- Proposed **Unified Benchmark-and-Decision Framework (UBDF)**
- Experimental methodology and pseudo-code for adaptive selection
- Multi-table comparison and figure-based presentation in IEEE format

## Repository Contents

- `main.tex` - Full LaTeX manuscript
- `references.bib` - BibTeX database with 14 cited references
- `ieeeconf.cls` - Required class/template file
- `Preparation_of_Papers_for_IEEE_Sponsored_Conferences_and_Symposia.pdf` - Compiled manuscript PDF
- `Cybersecurity_research_papers/` - Source research paper dataset used for analysis
- `README.md` - Project documentation and identity details

## Build and Compile Instructions

Use the following sequence to compile correctly with bibliography:

1. `pdflatex main.tex`
2. `bibtex main`
3. `pdflatex main.tex`
4. `pdflatex main.tex`

## Manuscript Format Notes

- The paper follows the provided IEEE-style class template (`ieeeconf.cls`).
- Citations are handled through `\cite{}` in `main.tex` and resolved from `references.bib`.
- The manuscript is written in formal academic style for a university cybersecurity research submission.

## Academic Use

This repository is intended for academic submission, portfolio documentation, and research learning in post-quantum cybersecurity.
