# EGFR Kinase Resistance Profiling: Structural Biophysics & Cheminformatics

[![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB.svg?logo=python&logoColor=white)](https://www.python.org/)
[![Biopython](https://img.shields.io/badge/Biopython-1.86-4B8BBE.svg)](https://biopython.org/)
[![RDKit](https://img.shields.io/badge/RDKit-cheminformatics-2B2D42.svg)](https://www.rdkit.org/)
[![PDB](https://img.shields.io/badge/PDB-1M17-red.svg)](https://www.rcsb.org/structure/1M17)
[![License](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

> **A reproducible computational profiling workflow for structural and chemical mechanisms of EGFR inhibitor resistance, focusing on the T790M gatekeeper mutation and C797S covalent-resistance mutation.**

**Author:** Muhammad Junaid  
**Project type:** Computational structural biology / cheminformatics  
**Primary notebook:** `egfr_resistance_profiling.ipynb`

---

## Overview

Resistance to EGFR tyrosine kinase inhibitors (TKIs) can arise through mutations that alter the geometry or chemistry of the kinase active site. This project uses a crystallographic EGFR template (`PDB 1M17`) together with lightweight structural and cheminformatics analyses to investigate two clinically important resistance mechanisms:

- **T790M** — a gatekeeper substitution associated with loss of sensitivity to first-generation reversible EGFR inhibitors.
- **C797S** — a covalent-site substitution that disrupts the cysteine required for irreversible binding by third-generation inhibitors such as osimertinib.

The workflow connects **experimental structural coordinates**, **distance-based pocket analysis**, **side-chain volume perturbation**, **ligand descriptor calculation**, **covalent-warhead detection**, and a **predefined ΔG benchmark matrix** into one auditable notebook.

### What this repository is designed to answer

1. Where are the EGFR gatekeeper and covalent-binding residues in the experimental structure?
2. How close are these residues to the co-crystallized inhibitor?
3. How large are the modeled side-chain volume changes for T790M and C797S?
4. Which physicochemical features distinguish the profiled TKIs?
5. Does the inhibitor structure contain an acrylamide Michael-acceptor motif?
6. How do the benchmark ΔG values illustrate the expected resistance patterns?

---

## Biological Context

EGFR is a receptor tyrosine kinase and an established therapeutic target in non-small-cell lung cancer (NSCLC).

The project focuses on a simplified resistance sequence:

**WT EGFR → T790M gatekeeper resistance → C797S covalent-site resistance**

### T790M

The T790M substitution replaces threonine with the larger methionine side chain. In this project, the modeled side-chain volume changes from **116.1 Å³ to 162.9 Å³**, corresponding to a **+46.8 Å³** increase.

The analysis treats this change as a structural perturbation that can reduce the compatibility of first-generation 4-anilinoquinazoline inhibitors with the ATP-binding pocket.

### C797S

C797S replaces cysteine with serine at the covalent-binding position. The mutation removes the cysteine thiol required for the canonical covalent-adduct mechanism of acrylamide-containing EGFR inhibitors.

In this workflow, C797S is therefore interpreted primarily as a **loss of covalent chemical competence**, rather than as a steric resistance mechanism.

---

## Reference Structure

The structural starting point is **PDB 1M17**, an X-ray structure of the human EGFR tyrosine kinase domain at **2.60 Å resolution**.

The RCSB entry identifies the co-crystallized small molecule as **AQ4**, the PDB ligand identifier associated with the erlotinib structure. The notebook therefore uses the PDB ligand code `AQ4` when performing coordinate-based contact analysis.

- **Structure:** `1M17`
- **Chain:** `A`
- **PDB gatekeeper position:** `THR 766`
- **Clinical/UniProt numbering used by the project:** `Thr790`
- **PDB covalent-site position:** `CYS 773`
- **Clinical/UniProt numbering used by the project:** `Cys797`
- **Resolution:** `2.60 Å`

See the [RCSB PDB 1M17 record](https://www.rcsb.org/structure/1M17) for the experimental structure and ligand annotation.

---

## Workflow

```text
                ┌──────────────────────────────┐
                │        PDB 1M17 / Chain A    │
                │   Experimental EGFR structure │
                └──────────────┬───────────────┘
                               │
                               ▼
                ┌──────────────────────────────┐
                │  Coordinate & Residue Mapping │
                │  T790 ↔ PDB Thr766           │
                │  C797 ↔ PDB Cys773           │
                └──────────────┬───────────────┘
                               │
             ┌─────────────────┴─────────────────┐
             ▼                                   ▼
┌────────────────────────────┐       ┌────────────────────────────┐
│ Ligand Contact Analysis    │       │ Mutational Perturbation    │
│ AQ4 ↔ residue distances    │       │ Thr→Met and Cys→Ser        │
│ 4 Å direct-contact cutoff  │       │ Side-chain volume changes  │
└──────────────┬─────────────┘       └──────────────┬─────────────┘
               │                                    │
               └────────────────┬───────────────────┘
                                ▼
                  ┌────────────────────────────┐
                  │ Cheminformatics / RDKit    │
                  │ MW, LogP, TPSA, HBD/HBA,  │
                  │ rotatable bonds, warhead   │
                  │ substructure detection     │
                  └──────────────┬─────────────┘
                                 │
                                 ▼
                  ┌────────────────────────────┐
                  │ Resistance Benchmark Matrix│
                  │ WT / T790M / C797S         │
                  │ ΔG values + mechanism      │
                  └──────────────┬─────────────┘
                                 │
                                 ▼
                  ┌────────────────────────────┐
                  │ CSV Tables + Figure Export │
                  │ results/                   │
                  └────────────────────────────┘
```

---

## Key Results

### 1. Experimental contact shell

The notebook calculates minimum heavy-atom distances between the AQ4 ligand and protein residues.

The modeled contact analysis identifies:

| PDB residue | Clinical residue | Minimum distance |
|---|---:|---:|
| `THR766` | `THR790` | **3.406 Å** |
| `CYS773` | `CYS797` | 4.727 Å |
| `MET769` | `MET793` | 2.699 Å |
| `ASP831` | `ASP855` | 3.105 Å |

A **≤4.0 Å** cutoff is used to define direct contact, while the notebook also records a **≤5.0 Å** local shell.

### 2. Side-chain volume perturbation

| Variant | Residue 790 | Volume | Residue 797 | Volume |
|---|---|---:|---|---:|
| WT | Thr | 116.1 Å³ | Cys | 108.5 Å³ |
| T790M | Met | 162.9 Å³ | Cys | 108.5 Å³ |
| C797S | Thr | 116.1 Å³ | Ser | 89.0 Å³ |

The modeled changes are:

- **T790M:** `+46.8 Å³`
- **C797S:** `−19.5 Å³`

These are geometric side-chain volume estimates, not results from molecular mechanics or molecular dynamics.

### 3. Ligand profiling

The notebook profiles:

- Gefitinib — first-generation, reversible
- Erlotinib — first-generation, reversible
- Osimertinib — third-generation, covalent

Calculated descriptors include:

- Molecular weight
- LogP
- TPSA
- H-bond donors
- H-bond acceptors
- Rotatable bonds
- Acrylamide-warhead substructure status

The covalent-warhead screen uses the SMARTS pattern:

```text
C=CC(=O)N
```

A positive SMARTS match indicates the presence of the queried structural motif; it is **not, by itself, proof of biological covalent reactivity**.

### 4. Benchmark resistance matrix

The notebook contains the following predefined ΔG benchmark values:

| Inhibitor | WT | T790M | C797S |
|---|---:|---:|---:|
| Gefitinib | −8.9 | −5.6 | −8.8 |
| Erlotinib | −9.1 | −5.8 | −9.0 |
| Osimertinib | −8.4 | −10.2 | −6.3 |

The project interprets these values as a compact mechanistic illustration:

- **T790M:** loss of first-generation inhibitor affinity is associated with the modeled gatekeeper steric perturbation.
- **C797S:** loss of the cysteine thiol removes the covalent-binding capability required by osimertinib.

> **Important:** these ΔG values are benchmark inputs embedded in the notebook. They are **not calculated by molecular dynamics, FEP, MM/GBSA, or alchemical free-energy calculations in this repository**. A publication-grade version should provide a primary citation for every benchmark value.

---

## Reproducibility

### Requirements

Recommended environment:

- Python **3.10+**
- Biopython
- RDKit
- NumPy
- pandas
- Matplotlib
- Jupyter Notebook

### Install dependencies

A minimal installation is:

```bash
python -m pip install numpy pandas matplotlib biopython jupyter
```

Install RDKit using the distribution method appropriate for your platform. For example, with Conda:

```bash
conda install -c conda-forge rdkit
```

### Run the notebook

Clone the repository and enter the project directory:

```bash
git clone <YOUR-GITHUB-REPOSITORY-URL>
cd egfr-kinase-resistance-profiling
```

Confirm that the structural input is available at:

```text
data/1M17.pdb
```

Then launch Jupyter:

```bash
jupyter notebook
```

Open:

```text
egfr_resistance_profiling.ipynb
```

Run the notebook from top to bottom.

The notebook automatically creates the `results/` directory when needed.

---

## Repository Structure

```text
egfr-kinase-resistance-profiling/
│
├── data/
│   └── 1M17.pdb
│
├── results/
│   ├── egfr_1m17_aq4_contacts.csv
│   ├── target_site_structural_summary.csv
│   ├── ligand_descriptors.csv
│   ├── resistance_affinity_matrix.csv
│   ├── evidence_summary.csv
│   ├── vina_grid_config.txt
│   └── fig_egfr_biophysical_profiling.png
│
├── egfr_resistance_profiling.ipynb
├── README.md
└── LICENSE
```

### Output files

| File | Purpose |
|---|---|
| `egfr_1m17_aq4_contacts.csv` | Residue-to-AQ4 minimum-distance analysis |
| `target_site_structural_summary.csv` | T790/C797 structural perturbation summary |
| `ligand_descriptors.csv` | RDKit ligand descriptors and warhead status |
| `resistance_affinity_matrix.csv` | WT/T790M/C797S benchmark ΔG matrix |
| `evidence_summary.csv` | Pipeline validation/evidence checks |
| `vina_grid_config.txt` | Reproducible binding-site grid coordinates |
| `fig_egfr_biophysical_profiling.png` | Four-panel summary visualization |

---

## What this project does — and does not — do

### Included

- Experimental PDB coordinate parsing
- Chain and residue validation
- PDB-to-clinical residue numbering mapping
- Distance-based ligand contact analysis
- Side-chain volume perturbation analysis
- RDKit molecular descriptor calculation
- 3D ligand conformer generation and MMFF94 optimization
- Acrylamide SMARTS substructure screening
- Export of reproducible CSV artifacts
- Visualization of structural and resistance metrics

### Not included

- Molecular dynamics simulations
- Explicit solvent modeling
- Protein backbone relaxation
- Explicit mutant structure generation followed by energy minimization
- Free-energy perturbation (FEP)
- MM/GBSA calculations
- Quantum-mechanical covalent reaction barriers
- Experimental validation
- Clinical outcome prediction

This distinction is important: the repository is a **structural/cheminformatics profiling workflow**, not a full physics-based binding-affinity prediction pipeline.

---

## Methodological Limitations

Several results should be interpreted as computational hypotheses rather than direct measurements.

1. **Static structure:** The analysis uses the crystallographic ground-state coordinates of `1M17`; conformational dynamics and solvent effects are not explicitly modeled.
2. **Geometric mutation model:** T790M and C797S are represented through side-chain volume/chemical interpretation rather than fully relaxed mutant structures.
3. **Contact cutoff:** A 4.0 Å distance threshold is a useful structural heuristic, not a universal definition of biochemical interaction.
4. **Warhead detection:** SMARTS matching detects a structural motif and does not establish reaction kinetics, accessibility, or covalent bond formation.
5. **ΔG benchmark provenance:** The notebook currently stores benchmark values directly. Primary literature/database citations should be attached to these values before using them as a publication-grade quantitative claim.
6. **Clinical interpretation:** Structural and benchmark trends should not be interpreted as patient-level treatment recommendations.

---

## Evidence & Data Provenance

### Structural data

The EGFR structure is sourced from the Protein Data Bank:

- **PDB ID:** `1M17`
- **Experimental method:** X-ray diffraction
- **Resolution:** 2.60 Å
- **Ligand identifier:** `AQ4`

Official record: https://www.rcsb.org/structure/1M17

### Chemical data

The notebook uses PubChem compound identifiers for:

- Gefitinib — CID `123631`
- Erlotinib — CID `176870`
- Osimertinib — CID `71496458`

The chemical structures are represented in the notebook by SMILES strings and processed with RDKit.

### Thermodynamic benchmarks

The ΔG matrix is explicitly labeled as a benchmark input rather than a newly computed free-energy result. The repository should be considered fully publication-ready only after the source literature for these numerical values has been added to the references.

---

## Citation

If you use this repository, please cite the project and the underlying structural resource.

### PDB structure

Stamos J, Sliwkowski MX, Eigenbrot C. Structure of the epidermal growth factor receptor kinase domain alone and in complex with a 4-anilinoquinazoline inhibitor. The `1M17` structure is available through the RCSB Protein Data Bank.

### Project

```text
 EGFR Kinase Resistance Profiling: Structural Biophysics & Cheminformatics.
```

---

## License

This project is released under the **MIT License**. See [`LICENSE`](LICENSE).

---

## Author

**Muhammad Junaid**

Computational Structural Biology • Bioinformatics • Cheminformatics

---

## Acknowledgments

This project uses open structural and cheminformatics resources including the **RCSB Protein Data Bank**, **Biopython**, **RDKit**, and **PubChem**.
