## Overview

1. Stores configuration for AI models (what labels they predict, where their weights are, etc.)
2. Stores endoscopy videos and their frames
3. Runs AI inference on those frames to detect things like: (polyp,blood etc.)
4. Most of the model setup comes from YAML files, which are then loaded into the database using a management command.


## YAML configuration files (under endoreg_db/data/).

### Types of AI Models : endoreg_db/data/ai_model_type/data.yaml
* multilabel_classification
* object_detection

### LabelSset : endoreg_db/data/ai_model_label/label-set/data.yaml
```yaml
- model: endoreg_db.label_set
  fields:
    name: "multilabel_classification_colonoscopy_default"
    version: 1
    labels:
      [
        "appendix",
        "blood",
        "diverticule",
        "grasper",
        "ileocaecalvalve",
        "ileum",
        "low_quality",
        "nbi",
        "needle",
        "outside",
        "polyp",
        "snare",
        "water_jet",
        "wound",
      ]
```
* **TODO** :: New label should be automatically created here:
* **Currently** : _label-set.yaml depends on label.yaml_

### Classification Labels: endoreg_db/data/ai_model_label/label/data.yaml
* appendix, ileocaecalvalve, polyp, water_jet, digital_chromo_endoscopy, instrument, wound, blood, ileum, low_quality, clip, outside, diverticule, grasper, nbi, needle, snare.

```yaml
- model: endoreg_db.Label
  fields:
    name: "appendix"
    label_type: "classification"
```
* **Link**: These labels are later grouped into LabelSets.

### Polyp/NICE classification labelsets, FIle: endoreg_db/data/ai_model_label/label-set/polyp_classifications.yaml
```yaml
- model: endoreg_db.LabelSet
  fields:
    name: "endoscopy_paris_classification"
    version: 1
    labels:
      [
        "paris_1s",
        "paris_1p",
        "paris_2a",
        "paris_2b",
        "paris_2c",
        "paris_3",
      ]

- model: endoreg_db.LabelSet
  fields:
    name: "endoscopy_nice_classification"
    version: 1
    labels:
      [
        "nice_1",
        "nice_2a",
        "nice_2b",
        "nice_3",
      ]

```
### Polyp Labels, File: endoreg_db/data/ai_model_label/label/polyp_classification.yaml
```
# Paris
- model: endoreg_db.Label
  fields:
    name: "paris_1s"
    label_type: "classification"
# NICE Classification
- model: endoreg_db.Label
  fields:
    name: "nice_1"
    label_type: "classification"


```
