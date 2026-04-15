# Annotation guide

## Objective
This guide defines the labeling rules used for the data center visual anomaly detection dataset.

## Class labels
- `0` — normal operating condition
- `1` — anomalous operating condition

## Normal class
An image is labeled as normal when:
- rack indicators appear stable and expected
- cabinet doors are closed or in expected maintenance state
- no visible overheating pattern is present
- no unauthorized human intervention is visible
- no visible abnormal lighting or power irregularity is present

## Anomalous class
An image is labeled as anomalous when at least one of the following is visible:
- overheating indicator or thermal warning pattern
- abnormal LED activity or warning light behavior
- unauthorized human intervention
- cabinet or power irregularity
- another visually clear abnormal operational state

## Review process
Each image should be checked for visual consistency, class correctness, and split assignment consistency. Ambiguous images should be excluded from the released dataset or documented separately.

## Localization data
If masks or bounding boxes are released, they should refer only to the visible anomalous region and should not include unrelated image background.
