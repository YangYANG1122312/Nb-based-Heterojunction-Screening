# Nb-Based Heterojunction Catalyst Screening

This repository contains the datasets associated with the manuscript:

"Physics-Informed Machine Learning-Guided Design of Nb-Based Heterojunction Catalysts for Accelerated Sulfur Redox Kinetics in Lithium-Sulfur Batteries"

## Dataset description

### 1. data_raw_single.csv

The raw dataset contains 92 Nb-based single-phase material records
and 24 initial descriptors covering chemical composition, crystal
structure, thermodynamic properties, and electronic properties.

Missing values are retained in the original dataset.

### 2. data_final_single.csv

The processed dataset contains 25 selected Nb-based single-phase
material records, including material descriptors, DFT-calculated
Li2S6 adsorption energies, machine-learning predictions, and
adsorption-region classifications.

## Key variables

- formula: Chemical formula
- Φ: Work function (eV)
- εd: d-band center (eV)
- Eads: DFT-calculated Li2S6 adsorption energy (eV)
- Eads_pred: Machine-learning-predicted Li2S6 adsorption energy (eV)
- adsorption_region: Adsorption classification (strong, moderate, or weak)

## Data usage

The datasets support descriptor analysis, machine-learning-assisted
adsorption-energy prediction, adsorption classification, and candidate
prioritization.

Details of data preprocessing, feature selection, machine-learning
methods, and heterojunction screening are provided in the manuscript
and Supporting Information.
