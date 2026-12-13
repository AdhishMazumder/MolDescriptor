# MolDescriptor

**A reproducible RDKit-based workflow for molecular descriptor calculation, chemical-space exploration, and chemical dataset quality control.**

[![Open in Colab](https://img.shields.io/badge/Open%20in-Google%20Colab-F9AB00?logo=googlecolab&logoColor=white)](https://colab.research.google.com/github/AdhishMazumder/MolDescriptor/blob/main/notebooks/MolDescriptor_Colab.ipynb)
[![Python](https://img.shields.io/badge/Python-3.9%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![RDKit](https://img.shields.io/badge/Cheminformatics-RDKit-2B7A78)](https://www.rdkit.org/)
[![Analysis](https://img.shields.io/badge/Analysis-Molecular%20Descriptors-8A5CF6)](#features)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Notebook validation](https://github.com/AdhishMazumder/MolDescriptor/actions/workflows/notebook-check.yml/badge.svg)](https://github.com/AdhishMazumder/MolDescriptor/actions/workflows/notebook-check.yml)

MolDescriptor is a notebook-based cheminformatics project for calculating interpretable molecular properties from SMILES datasets, performing structure-aware quality control, exploring descriptor distributions and correlations, and visualising molecular chemical space.

The workflow is designed for reproducible exploratory analysis and educational use. It is not a substitute for expert chemical curation, validated property-prediction models, or regulatory-quality workflows.

---

## Table of contents

- [Features](#features)
- [Workflow](#workflow)
- [Repository structure](#repository-structure)
- [Getting started](#getting-started)
- [Input format](#input-format)
- [Calculated descriptors](#calculated-descriptors)
- [Visual analytics](#visual-analytics)
- [Output files](#output-files)
- [Methodological notes and limitations](#methodological-notes-and-limitations)
- [Reproducibility](#reproducibility)
- [Citation](#citation)
- [Author](#author)

## Features

- **SMILES parsing:** convert input strings into RDKit molecular graphs and record parsing failures.
- **Canonical representation:** generate canonical isomeric SMILES for reproducible structure representation.
- **Duplicate screening:** identify exact repeated canonical isomeric SMILES within the supplied dataset.
- **Molecular descriptors:** calculate a curated panel of 2D physicochemical and topological descriptors.
- **Quality control:** flag invalid structures, duplicate representations, and missing descriptor values without silently deleting records.
- **Group-aware analysis:** compare descriptor distributions across supplied molecular groups.
- **Correlation analysis:** examine Spearman correlations between molecular descriptors.
- **Chemical-space mapping:** use standardised descriptor values and principal component analysis (PCA) for exploratory projection.
- **Structure gallery:** render parsed molecular structures for visual inspection.
- **Interactive exploration:** select descriptors and inspect group-wise distributions using notebook widgets.
- **Data export:** save processed structures, descriptor tables, QC summaries, and group-level summaries as CSV files.

## Workflow

```mermaid
flowchart TD
    A[SMILES CSV or example data] --> B[Input validation]
    B --> C[RDKit molecular parsing]
    C --> D{Structure parsed?}
    D -->|No| E[Record parsing failure]
    D -->|Yes| F[Canonical isomeric SMILES]
    F --> G[2D descriptor calculation]
    G --> H[Quality-control flags]
    H --> I[Exploratory visualisation]
    I --> J[Distributions and correlations]
    I --> K[PCA chemical-space map]
    J --> L[CSV exports]
    K --> L
    E --> M[QC summary]
    H --> M
```

## Repository structure

```text
MolDescriptor/
├── .github/
│   └── workflows/
│       └── notebook-check.yml
├── examples/
│   └── example_smiles.csv
├── notebooks/
│   └── MolDescriptor_Colab.ipynb
├── CITATION.cff
├── LICENSE
├── README.md
└── requirements.txt
```

## Getting started

### Option 1: Google Colab

The simplest way to use MolDescriptor is through Google Colab:

1. Select **Open in Colab** at the top of this page.
2. Run the dependency installation cell.
3. Execute the notebook from top to bottom.
4. Use the built-in example dataset or upload a CSV containing SMILES.
5. Review the descriptor tables, QC flags, plots, and exported CSV files.

### Option 2: Run locally

Clone the repository:

```bash
git clone https://github.com/AdhishMazumder/MolDescriptor.git
cd MolDescriptor
```

Install the dependencies:

```bash
python -m pip install -r requirements.txt
```

Launch Jupyter:

```bash
jupyter notebook notebooks/MolDescriptor_Colab.ipynb
```

The notebook contains a Colab-compatible installation cell. In a local environment, dependencies may instead be installed from `requirements.txt`.

## Input format

The notebook expects a CSV file with a `SMILES` column. `Name` and `Group` columns are optional but recommended.

| Name | SMILES | Group |
|---|---|---|
| Aspirin | `CC(=O)Oc1ccccc1C(=O)O` | Aromatic-rich |
| Caffeine | `Cn1c(=O)c2c(ncn2C)n(C)c1=O` | Heteroatom-rich |

A demonstration dataset is included in the notebook and in `examples/example_smiles.csv`.

If your file uses different column names, update the `SMILES_COLUMN`, `NAME_COLUMN`, and `GROUP_COLUMN` settings in the input section of the notebook.

## Calculated descriptors

| Descriptor | Interpretation | Unit / scale |
|---|---|---|
| Molecular weight | Average molecular mass | Da |
| Exact molecular weight | Monoisotopic mass | Da |
| cLogP | Calculated octanol/water partition estimate | Dimensionless |
| TPSA | Topological polar surface area | Å² |
| HBD / HBA | Hydrogen-bond donor / acceptor counts | Count |
| Rotatable bonds | Simplified flexibility descriptor | Count |
| Heavy atoms | Non-hydrogen atom count | Count |
| Ring count | Ring count according to RDKit implementation | Count |
| Fraction Csp³ | Fraction of carbon atoms that are sp³ hybridised | 0 to 1 |
| BertzCT | Graph-theoretical molecular complexity | Dimensionless |
| Aromatic rings | Aromatic ring count | Count |
| Aliphatic rings | Aliphatic ring count | Count |
| Heteroatoms | Non-carbon, non-hydrogen atom count | Count |

## Visual analytics

The notebook includes several complementary visual representations:

- Parsing outcome and structure-level QC summaries.
- Descriptor calculation completeness.
- Group composition.
- Multi-panel histograms and density estimates for selected descriptors.
- Grouped boxplots with individual observations.
- Spearman descriptor-correlation heatmap.
- PCA chemical-space projection, coloured by molecular group.
- PCA loading heatmap.
- Molecular structure gallery.
- Interactive descriptor distribution explorer.

The visualisation palette distinguishes molecular groups and uses diverging colour maps for signed correlation and loading values. The notebook retains static plots so the core analysis remains inspectable even when notebook widgets are unavailable.

## Output files

The notebook writes output files to `moldescriptor_outputs/`:

| File | Contents |
|---|---|
| `moldescriptor_processed.csv` | Original input fields, canonical SMILES, calculated descriptors, and QC flags |
| `moldescriptor_qc_summary.csv` | Counts and percentages for QC checks |
| `moldescriptor_group_summary.csv` | Group-wise descriptor summary statistics |
| `moldescriptor_environment.csv` | Python and package version record |

Invalid records are retained in the processed table with missing descriptor values and explicit QC flags. No records are silently removed.

## Methodological notes and limitations

- Successful RDKit parsing means that a molecular graph could be constructed from the input string. It does not establish chemical correctness, biological activity, or experimental validity.
- Canonical isomeric SMILES matching identifies exact repeated canonical representations within this dataset. It is not a complete chemical-equivalence or duplicate-resolution strategy.
- This workflow does not perform tautomer canonicalisation, pH-dependent charge normalisation, salt stripping, or expert chemical curation.
- cLogP is a calculated estimate, not an experimental logP or logD measurement.
- TPSA and hydrogen-bond counts are descriptors, not direct measurements of permeability or solubility.
- Rotatable bond count is a simplified flexibility descriptor.
- The heuristic molecular groups are visual aids only. Use scientifically justified labels for formal comparisons.
- PCA is an exploratory projection and is sensitive to descriptor selection, scaling, dataset composition, and missing-data policy.
- The workflow does not predict potency, toxicity, pharmacokinetics, target binding, or clinical outcomes.
- Descriptor values depend on the toolkit and descriptor implementation. Record software versions when reporting results.

## Reproducibility

For reproducible use:

1. Preserve the original input file and document its provenance.
2. Record the date, source, and version of the dataset.
3. Document any structure standardisation decisions.
4. Record the descriptor panel and software versions.
5. Report missing records and exclusion criteria.
6. Preserve the notebook and exported tables alongside the analysis.

## Citation

If you use MolDescriptor in academic work, please cite the repository and the underlying RDKit project. A `CITATION.cff` file is provided for GitHub citation support.

- RDKit: https://www.rdkit.org/
- RDKit documentation: https://www.rdkit.org/docs/

## Author

**Adhish Mazumder**

- GitHub: [AdhishMazumder](https://github.com/AdhishMazumder)
- Google Scholar: [Profile](https://scholar.google.com/citations?user=gkdwT58AAAAJ&hl=en)
- ResearchGate: [Profile](https://www.researchgate.net/profile/Adhish-Mazumder-2)
- Email: [adhish.mazumder@gmail.com](mailto:adhish.mazumder@gmail.com)

---

*MolDescriptor is an independent research utility for transparent, reproducible molecular descriptor analysis.*
