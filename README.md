# One Health Comparative Genomics: AMR & Virulence Profiling in *Salmonella enterica*

Reproducible Python and Jupyter Notebook pipeline developed for my M.Sc. Zoology dissertation (**University of Kota**, Oct 2024 – Oct 2026) to perform large-scale **One Health** comparative genomic profiling of antimicrobial resistance (AMR) determinants and virulence factors across Indian *Salmonella enterica* isolates.

> **Note:** Notebook cell outputs and thesis figures are cleared in this repository while peer-reviewed manuscripts derived from this work are in preparation.

---

## Overview

- **Cohort Curation:** Audited **1,644** Indian *Salmonella enterica* isolate records (`1,246` One Health-classified) and resolved unique GenBank Assembly accessions into a validated **1,188-genome** dataset spanning **Human (1,031)**, **Aquatic (96)**, and **Livestock (61)** sources.
- **Automated Genome Retrieval:** Resumable NCBI Entrez (`Biopython`) + HTTPS downloader for `.fna.gz` assemblies.
- **Annotation & Profiling:** Parsed **NCBI AMRFinderPlus** outputs (`91` AMR determinants across `1,183` AMR-annotated genomes) and **VFDB** BLAST outputs (`≥90%` identity, `≥80%` coverage, `E-value ≤ 1e-10`; `313` unique virulence genes across `1,188` assemblies).
- **Statistical & Network Analysis:** Applied non-parametric and exact hypothesis tests (`Kruskal-Wallis`, `chi-square`, `Fisher-Freeman-Halton` Monte Carlo / permutation tests in `SciPy`) and constructed thresholded gene co-occurrence networks (`NetworkX`) and comparative visualizations (`Matplotlib`, `Seaborn`).

---

## Pipeline Structure

| Step | Notebook | Purpose |
|---|---|---|
| 01 | [`notebooks/01_metadata_cleaning.ipynb`](notebooks/01_metadata_cleaning.ipynb) | Audit raw metadata, resolve duplicates, and classify Human, Livestock, and Aquatic One Health groups |
| 02 | [`notebooks/02_genome_selection.ipynb`](notebooks/02_genome_selection.ipynb) | Filter One Health isolates to unique GenBank Assembly accessions (`n = 1,188`) |
| 03 | [`notebooks/03_genome_quality_assessment.ipynb`](notebooks/03_genome_quality_assessment.ipynb) | Verify genome assembly availability and One Health sector distribution |
| 04 | [`notebooks/04_ncbi_genome_retrieval.ipynb`](notebooks/04_ncbi_genome_retrieval.ipynb) | Resumable GenBank assembly retrieval via NCBI Entrez & HTTPS |
| 05 | [`notebooks/05_amr_gene_profiling.ipynb`](notebooks/05_amr_gene_profiling.ipynb) | AMR determinant profiling across One Health sectors |
| 06 | [`notebooks/06_virulence_gene_profiling.ipynb`](notebooks/06_virulence_gene_profiling.ipynb) | VFDB BLAST parsing, virulence gene profiling, and co-occurrence visualization |
| 07 | [`notebooks/07_statistical_analysis.ipynb`](notebooks/07_statistical_analysis.ipynb) | Chi-square and exact Monte Carlo / permutation tests across sectors |
| 08 | [`notebooks/08_amr_network_and_diversity_analysis.ipynb`](notebooks/08_amr_network_and_diversity_analysis.ipynb) | AMR diversity metrics, resistance-class mapping, heatmaps, and `NetworkX` co-occurrence graphs |

---

## Tech Stack

- **Language & Environment:** Python 3, Jupyter Notebook
- **Bioinformatics & Retrieval:** `biopython` (`Bio.Entrez`), `requests`, BLAST+, NCBI AMRFinderPlus, VFDB
- **Data & Statistics:** `pandas`, `numpy`, `scipy`
- **Networks & Visualization:** `networkx`, `matplotlib`, `seaborn`

---

## Quickstart

```bash
# 1. Create and activate a virtual environment
python -m venv .venv
# Windows: .venv\Scripts\activate  |  Linux/macOS: source .venv/bin/activate

# 2. Install Python dependencies
pip install -r requirements.txt

# 3. (Required for Notebook 04) Set your email for NCBI Entrez requests
# Windows PowerShell: $env:NCBI_EMAIL = "your_email@example.com"
# Linux/macOS:        export NCBI_EMAIL="your_email@example.com"

# 4. Launch Jupyter and run notebooks 01 -> 08 in order
jupyter notebook
```

Place your raw isolate metadata table at `Data/Raw/isolates.tsv` relative to the project root before running Notebook 01.

---

## Author

**Luv Sharma** — M.Sc. Zoology (Cell Biology Specialization), University of Kota  
LinkedIn: [linkedin.com/in/luvsharma23](https://www.linkedin.com/in/luvsharma23/)
