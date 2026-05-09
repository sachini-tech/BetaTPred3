# BetaTPred3: In Silico Platform for Predicting and Designing β-Turns in Proteins

Welcome to the official repository for BetaTPred3, a comprehensive in silico platform for analyzing, predicting, and designing β-turns in proteins. This resource is designed to support researchers in structural biology, protein engineering, and computational drug discovery.

Web Server: https://webs.iiitd.edu.in/raghava/betatpred3/
Algorithm Details: http://crdd.osdd.net/raghava/betatpred3/algo.html

## Citation

Singh, H., Singh, S., & Raghava, G. P. S. (2015).
In silico platform for predicting and initiating β-turns in a protein at desired locations.
*Proteins: Structure, Function, and Bioinformatics*, 83(5), 910–921.
https://doi.org/10.1002/prot.24783


## About the Platform

BetaTPred3 is an updated and significantly expanded in silico platform for the prediction and design of β-turns in protein sequences. β-turns are the most common type of non-repetitive secondary structures, constituting on average 25% of all residues in protein chains. They play key roles in protein folding, stability, and molecular recognition.

This platform introduces a novel **turn-level prediction approach** — predicting the complete β-turn as a unit of four consecutive residues, rather than predicting individual residues. This is a fundamental methodological improvement over all prior methods.

Data sources integrated include:

* Protein Data Bank (PDB) — ~20,000 chains analyzed for propensity calculation
* BT426 — classic benchmark dataset (426 chains, 25% sequence identity cutoff)
* BT6376 — large, latest dataset of 6376 nonredundant protein chains


## Key Features

**Best Model Performance**

* BetaTPred3 (Random Forest): 79% accuracy, 0.51 MCC on BT426 dataset
* Propensity-based method: 82% accuracy using ~18,000 PDB-derived propensity scores
* Comparable to or better than all existing methods on the BT426 benchmark

**Comprehensive Dataset**

* ~20,000 PDB chains used for residue and pair propensity analysis
* BT426: standard benchmark for comparison with prior methods
* BT6376: large nonredundant dataset for improved training and validation

**Rich Feature Set (Random Forest Model)**

* Binary profile of tetrapeptide
* Evolutionary information via PSSM (Position-Specific Scoring Matrix) profile
* PSIPRED-predicted secondary structure of the tetrapeptide

**Multiple Prediction Approaches**

* Random Forest (BetaTPred3) — best overall predictor
* Propensity-based method — uses position-specific scores from ~18,000 PDB chains
* Turn-level prediction method — predicts the complete β-turn, not individual residues
* β-turn type prediction — nine types classified by dihedral angles (I, I', II, II', VIII, VIa1, VIa2, VIb, IV)


## Overview

BetaTPred3 provides five functional modules:

* **Predict (Random Forest)** — submits a protein sequence for β-turn prediction using the RF-based BetaTPred3 model with binary profile, PSSM, and PSIPRED features
* **Predict (Propensity)** — predicts β-turns using position-based propensity scores derived from ~18,000 PDB structures; provides scores for all possible tetrapeptides in the sequence
* **Predict (Turn Level)** — predicts complete β-turns as four-residue units; the first method to implement turn-level rather than residue-level prediction
* **Predict (β-Turn Types)** — classifies predicted β-turns into nine structural types with improved accuracy over prior methods
* **Design / Mutation Module** — performs all possible single-residue mutations in a tetrapeptide to increase or decrease β-turn formation probability; identifies minimum mutations required to initiate or break a β-turn at a desired location


### Structural Background

A β-turn forms a tight loop when the carbonyl oxygen of residue *i* forms a hydrogen bond with the amide proton of residue *i+3*. This hydrogen bond stabilizes the structure and allows the protein backbone to reverse direction. Key characteristics:

* Composed of four consecutive amino acids (tetrapeptide)
* Stabilized by an i → i+3 hydrogen bond
* Constitute ~25% of all residues in protein chains
* Nine structural subtypes classified by backbone dihedral angles (φ, ψ) at positions i+1 and i+2


### Positional Residue Preference Analysis

The platform provides analysis of amino acid preferences at each of the four positions within β-turns, derived from ~20,000 PDB chains:

* Positional single-residue propensity scores for all 20 amino acids
* Pairwise positional propensity scores for residue pairs within the tetrapeptide
* Users can map their sequence and view propensity scores for every possible tetrapeptide window


### Comparison with Prior Methods

| Method | Approach | MCC (BT426) |
|---|---|---|
| BetaTPred (Kaur & Raghava, 2002) | Statistical / Markov chain | 0.26 |
| BTPred (Shepherd et al.) | Neural network + secondary structure | 0.34 |
| Kim's method | K-nearest neighbor | 0.40 |
| Fuchs & Alix | Propensity + PSSM + SS | 0.42 |
| NetTurnP | Neural network + evolutionary info | 0.50 |
| **BetaTPred3 (This Study)** | **Random Forest + PSSM + PSIPRED** | **0.51** |

> BetaTPred3 also introduced the first turn-level prediction approach and the first mutation-design module for β-turn engineering.


### Limitations

* BetaTPred3 performance has since been surpassed by deep learning approaches (e.g., DeepDIN/MUFold-BetaTurn) on the BT6376 benchmark
* Prediction is sequence-based; structural context beyond the tetrapeptide window is not directly modeled
* Turn-type classification accuracy is highest for types I and II; rarer types remain challenging


## Applications

* Protein structure prediction and analysis
* Protein engineering and stability design
* Drug target identification in loop regions
* Epitope prediction and vaccine design
* Molecular recognition and protein–protein interaction studies
* Initiation or disruption of β-turns at desired protein locations
* Benchmarking new β-turn prediction algorithms


## Contact & Authors

**Prof. Gajendra P. S. Raghava**
raghava@iiitd.ac.in
http://webs.iiitd.edu.in/raghava/


## License

This resource is distributed under open academic use terms.
© 2015 Wiley Periodicals, Inc.
*Proteins: Structure, Function, and Bioinformatics*, 83(5), 910–921.


## Acknowledgements

Supported by:

* CSIR-Institute of Microbial Technology (IMTECH), Chandigarh
* Department of Biotechnology (DBT), Government of India

We acknowledge all researchers whose structural data deposited in the Protein Data Bank contributed to the propensity calculations and benchmarking in this study.
