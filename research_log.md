# **Research Log**

**Project:** *Is the Model Reading the Disease or the Hospital?*
**Research Area:** Medical AI, Domain Generalization, Shortcut Learning
**Framework:** PyTorch

*Project start date: December 30, 2026*

## **Research Question**
*To what extent does a chest X-ray classifier's predictive performance depend on institution-specific image characteristics and treatment-related shortcuts, rather than disease-relevant features, as measured by cross-institutional generalization and performance stratified by treatment status?*

**Development Environment:** Google Colab

**Version Control and Documentation:** GitHub

## Datasets (checked 2026-12-31)

**NIH ChestX-ray14**: 112,120 frontal X-rays, 30,805 patients
- Source: https://nihcc.app.box.com/v/ChestXray-NIHCC (open access, attribution required)
- Metadata: `Data_Entry_2017_v2020.csv`. Patient ID is a column; labels are pipe-separated in `Finding Labels`
- Labels mined from reports by NLP (noisy)
- Cite: Wang et al., CVPR 2017

**CheXpert**: 224,316 X-rays, 65,240 patients (Stanford, 2002–2017)
- Official source: Stanford AIMI, requires login + research use agreement (registered: 2026-12-30)
- Official download unavailable: returns "BlobNotFound" error; AIMI site now points to Redivis, where only CheXpert Plus is listed.
- Working copy: Kaggle "CheXpert-v1.0-small" (11.47 GB), an unofficial re-upload, not distributed by Stanford. Used for personal, non-commercial learning; will switch to the official source if access becomes available.
- Patient ID parsed from `Path`; labels 1 / 0 / -1 (uncertain) / blank
- Valid set is radiologist-labeled but small (~200 patients)
- Cite: Irvin et al., AAAI 2019

**Shared labels:** Atelectasis, Cardiomegaly, Edema, Pleural Effusion (NIH: "Effusion"), Pneumothorax

---

## Project Infrastructure
* Google Colab as the development environment
* Python selected as the primary programming language
* Project documentation and code will be maintained in GitHub
* Dataset files will be stored separately and will not be uploaded to GitHub

---

## Decisions
 
| Date | Decision | Reason |
|---|---|---|
| 2026-12-30 | Use NIH ChestX-ray14 + CheXpert | Two large public datasets from different hospitals |
| 2026-12-30 | Use Kaggle CheXpert-small mirror | Official full version is 471 GB; too big for Colab/Kaggle |
| ____ | Uncertain (-1) labels → ____ | ____ |

---

## Experiments
 
| Date | Run | Train → Test | Model | Key settings | AUROC (mean) | Notes |
|---|---|---|---|---|---|---|
| **EXAMPLE** 2027-xx-xx | R01 | N/A | N/A | N/A | N/A | N/A |
| **EXAMPLE** 2027-xx-xx | R02 | N/A | N/A | N/A | N/A | N/A |

---

## Reading Notes
 
- **Zech et al., 2018 (PLOS Medicine).**
- **Oakden-Rayner et al., 2020, "Hidden stratification."**
- **Irvin et al., 2019 (CheXpert paper).**

--- 

## Entries
 
### 2026-12-30
- **Did:** Chose project (shortcut learning in chest X-ray models). Wrote research question and H1–H3. Checked access for both datasets.
- **Found:** NIH is open access; the metadata file is now `Data_Entry_2017_v2020.csv`. CheXpert needs Stanford registration; the official download is 471 GB, so I'll use the 11.47 GB Kaggle mirror. CheXpert has a "Support Devices" label that could help with H3.
- **Problems:** None yet.
- **Next:** Register with Stanford AIMI. Read Zech 2018 and Oakden-Rayner 2020. Set up a Kaggle notebook with both datasets attached.

### 2026-12-31
- **Did:** Completed CheXpert data audit. Nearly completed NIH audit.
- **Found:** 223,414 training images from 64,540 patients; 65.0% of patients have multiple images; labels are 1, 0, -1, NaN; 85.5% frontal, 14.5% lateral; 59.4% male, 40.6% female, one unknown; no patient overlap between training and validation 
- **Next:** Finish NIH audit; compare label prevalence across datasets.
