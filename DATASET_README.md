# Dataset documentation

## Dataset title
Data Center Visual Anomaly Detection Dataset

## Description
This dataset was prepared for the study “Optimizing Large Visual Models to Detect Abnormal Behavior in Data Centers”. It contains 12,500 RGB images representing normal and anomalous operating conditions in data center environments.

## Composition
- Total images: 12,500
- Normal samples: 9,000
- Anomalous samples: 3,500
- Image resolution: 224 × 224 pixels
- Image type: RGB
- Split: 70% training, 15% validation, 15% testing

## Anomaly categories
- overheating
- abnormal LED activity
- unauthorized human intervention
- cabinet or power irregularity
- other visually observable abnormal condition

## Included files
- `data/metadata.csv`
- `data/labels.csv`
- `data/splits.csv`

## Directory structure
- `data/images/train/normal`
- `data/images/train/anomaly`
- `data/images/val/normal`
- `data/images/val/anomaly`
- `data/images/test/normal`
- `data/images/test/anomaly`

## Annotation policy
All samples were manually reviewed to ensure consistent binary labeling. Anomaly categories were assigned to visually observable cases only. The released split file preserves the train, validation, and test partition used in the manuscript.

## Reproducibility note
The public package is designed to support independent validation and benchmarking. Authors should place the final image assets into the prepared folders before public archival.

## Citation
If you use this dataset, please cite the associated article and the final repository record with DOI.
