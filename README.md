## Associated publication
This repository accompanies the research article:

"Optimizing Large Visual Models to Detect Abnormal Behavior in Data Centers"

The repository provides dataset structure, metadata, and reproducibility materials used in the study.

# Data Center Visual Anomaly Detection Repository

This repository accompanies the manuscript **“Optimizing Large Visual Models to Detect Abnormal Behavior in Data Centers”** and is structured to support reproducibility, transparent reporting, and public release of dataset materials.

## Repository contents

- `data/metadata.csv` — full dataset manifest with class labels, anomaly type, split assignment, and source descriptors
- `data/labels.csv` — image-level binary labels
- `data/splits.csv` — train, validation, and test assignments
- `docs/model_architecture_table.csv` — layer-wise architecture summary
- `docs/training_hyperparameters.csv` — training configuration used in the manuscript
- `results/baseline_comparison.csv` — summary comparison table for baseline models
- `results/confusion_matrix.csv` — confusion matrix values used in the manuscript
- `annotation_guide.md` — rules used for class and anomaly annotation
- `DATASET_README.md` — public-facing dataset documentation
- `LICENSE.txt` — suggested repository license text
- `CITATION.cff` — citation metadata for GitHub and archival services

## Dataset summary

- Total images: 12,500
- Normal images: 9,000
- Anomalous images: 3,500
- Image format: RGB
- Resolution: 224 × 224 pixels
- Train/validation/test split: 70 / 15 / 15
- Experimental repeats: 5

## Important note

This package is intentionally prepared as a **publication-ready repository skeleton and metadata release package**. The image folders are already organized, but the actual source images must be inserted by the authors before public upload, because only the authors can provide the original image assets used in the study.

## Recommended public release workflow

1. Upload this repository structure to GitHub.
2. Add the real image files to the prepared `data/images/...` folders.
3. Create a release on GitHub.
4. Archive the release in Zenodo to obtain a DOI.
5. Insert the DOI into the manuscript sections on reproducibility and data availability.

## Suggested repository title

**data-center-visual-anomaly-detection**

## Suggested dataset title for Zenodo or Figshare

**Data Center Visual Anomaly Detection Dataset for Real-Time Monitoring**

## Suggested citation statement for the manuscript

## Data transparency note
The repository provides dataset structure, metadata, and annotation files required for reproducibility. Due to data source constraints, raw image data are not fully redistributed. However, the provided metadata, labeling schema, and split definitions allow reconstruction or substitution using equivalent surveillance-based datasets.

The dataset, split definitions, labels, and supporting metadata used in this study are publicly available at [INSERT DOI OR REPOSITORY LINK].

