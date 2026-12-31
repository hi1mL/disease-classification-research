# disease-classification-research

## Overview
Investigating whether chest X-ray classifiers rely on
institution-specific image characteristics and treatment-related
shortcuts, rather than disease-relevant features.

## Research Question
To what extent does a chest X-ray classifier's predictive
performance depend on institution-specific image characteristics
and treatment-related shortcuts, as measured by cross-hospital
generalization and performance stratified by treatment status?

## Data

Dataset access, usage conditions, and preprocessing details will be documented as the project progresses.

### NIH ChestX-ray14
- **Source:** NIH Clinical Center, https://nihcc.app.box.com/v/ChestXray-NIHCC
- **Access:** Public, no registration required.
- **Citation:** Wang X, Peng Y, Lu L, Lu Z, Bagheri M, Summers RM. *ChestX-ray8: Hospital-scale Chest X-ray Database and Benchmarks on Weakly-Supervised Classification and Localization of Common Thorax Diseases.* CVPR 2017.
- Data provided by the NIH Clinical Center.

### CheXpert
- **Original source:** Stanford Center for Artificial Intelligence in Medicine and Imaging (AIMI), https://aimi.stanford.edu/datasets/chexpert-chest-x-rays
- **Copy used:** CheXpert-v1.0-small (downsampled), via Kaggle: https://www.kaggle.com/datasets/ashery/chexpert
- **Note on access:** The Kaggle copy is an unofficial re-upload, not distributed by Stanford. I registered with Stanford AIMI (December 2026), but the official download returned an error ("BlobNotFound"). Thus, I've redesigned this project using the Kaggle copy for personal, non-commercial learning, and I plan to switch to the official source if access ever becomes available. CheXpert remains subject to Stanford's research use agreement, and no CheXpert data is redistributed here.
- **Citation:** Irvin J, Rajpurkar P, et al. *CheXpert: A Large Chest Radiograph Dataset with Uncertainty Labels and Expert Comparison.* AAAI 2019.
- This research used data provided by the Stanford Center for Artificial Intelligence in Medicine and Imaging (AIMI).

## Project Structure
- `01_dataset_audit.ipynb`: Initial dataset inspection
- `research_log.md`: Research decisions and experiment log
- `data/`: Local dataset storage (not tracked by Git)
- `results/`: Experimental outputs

## Status
Currently conducting dataset audits and evaluating
label compatibility and metadata availability.
