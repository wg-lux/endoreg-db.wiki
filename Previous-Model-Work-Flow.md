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
```yaml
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

### Video segmentation labels : endoreg_db/data/ai_model_video_segmentation_label/base_segmentation.yaml
* upper_gi, lower_gi, esophagus, stomach, duodenum, colon, ileum, low_quality, outside, bli, instrument, appendix, blood, diverticule, grasper, ileocaecalvalve, nbi, needle, polyp, snare, water_jet, wound
* It grouped as Video segmentation label set:

### Video segmentation label set, File: endoreg_db/data/ai_model_video_segmentation_labelset/data.yaml
```yaml
- model: endoreg_db.video_segmentation_label_set
  fields:
    name: "colonoscopy_video_segmentation_raw"
    labels: [
      "appendix", "blood", "diverticule", "grasper",
      "ileocaecalvalve", "ileum", "low_quality",
      "nbi", "needle", "outside", "polyp",
      "snare", "water_jet", "wound"
    ]

```
* So,  we have a segmentation label set called: ```colonoscopy_video_segmentation_raw```

### AiModel definition (the main “logical” model),File: endoreg_db/data/ai_model/data.yaml
```yaml
- model: endoreg_db.ai_model
  fields:
    name: "image_multilabel_classification_colonoscopy_default"
    description: "Image multilabel classification model"
    model_type: "multilabel_classification"
    video_segmentation_labelset: "colonoscopy_video_segmentation_raw"
```
* AiModel.name = "image_multilabel_classification_colonoscopy_default"
* model_type = "multilabel_classification" (from ModelType)
* video_segmentation_labelset = "colonoscopy_video_segmentation_raw" (from VideoSegmentationLabelSet)

### ModelMeta configuration (model version + config), File: endoreg_db/data/ai_model_meta/default_multilabel_classification.yaml
```yaml
- model: endoreg_db.model_meta
  fields:
    name: "image_multilabel_classification_colonoscopy_default"
    version: "1"
    model: "image_multilabel_classification_colonoscopy_default"
    labelset: "multilabel_classification_colonoscopy_default"
    labelset_version: 1
    activation: "sigmoid"
    mean: "0.485,0.456,0.406"
    std: "0.229,0.224,0.225"
    size_x: 224
    size_y: 224
    axes: "CHW"
    batchsize: 32
    num_workers: 4
    description: "Default colonoscopy image multilabel classification model from YAML"
  setup_config:
    is_primary_model: true
    weight_filenames:
      - "colo_segmentation_RegNetX800MF_6.safetensors"
      - "image_multilabel_classification_colonoscopy_default_v1_*.safetensors"
    huggingface_fallback:
      repo_id: "wg-lux/colo_segmentation_RegNetX800MF_base"
      filename: "colo_segmentation_RegNetX800MF_base.safetensors"

```
This row links everything together:

* It belongs to the AiModel "image_multilabel_classification_colonoscopy_default".
* Uses LabelSet = "multilabel_classification_colonoscopy_default" version 1.
* Uses:
  * activation: sigmoid
  * mean/std: ImageNet
  * input size: 224×224
  * axes: "CHW" (will be parsed later)
  * batchsize, num_workers.

setup_config hints:
* Try to use local files that match weight_filenames.
* If not available, fallback to Hugging Face repo wg-lux/colo_segmentation_RegNetX800MF_base.
Important: This is currently only ModelMeta definition from YAML.

## DATA LOADING
### Command : python manage.py load_base_db_data
* This command is like a master script.
* It does NOT load YAML itself.
* It just calls many other commands in the correct order.
* Inside ```handle()```
```python
call_command("load_tag_data", ...)
call_command("load_information_source", ...)
...
call_command("load_ai_model_label_data", ...)
call_command("load_ai_model_data", ...)

```

```
load_base_db_data  calls load_ai_model_data
load_ai_mode_data calls l_data  uses dataloader.py
``` 
##### Generic loader - File: endoreg_db/utils/dataloader.py
* It reads .yaml files and turns them into Django model entries.
* Handles foreign keys (relations) and many-to-many fields.
* So here is exactly how it works:

``` endoreg_db/management/commands/load_base_db_data.py calls : load_ai_model_data ```

```load_ai_model_data says: (imports two functions from endoreg_db/utils/dataloader.py)``` 
* For ModelType : use folder endoreg_db/data/ai_model_type
* For AiModel : use folder endoreg_db/data/ai_model
* For ModelMeta : use folder endoreg_db/data/ai_model_meta
* For VideoSegmentationLabel : use ai_model_video_segmentation_label
* For VideoSegmentationLabelSet : use ai_model_video_segmentation_labelset

```load_model_data_from_yaml: (in endoreg_db/utils/dataloader.py)```
* Goes into that folder,
* Reads all .yaml files,
* Sends their content to load_data_with_foreign_keys.

```load_data_with_foreign_keys: (in endoreg_db/utils/dataloader.py)```
* Turns each YAML entry into a Django database row,
* Resolves foreign keys (labelset, model_type, etc.),
* Handles many-to-many (labels list in a LabelSet),
* Creates or updates objects.

## Django model registry – AiModel, ModelMeta, LabelSet

### ModelMeta class File: ```endoreg_db/models/metadata/model_meta.py```
```ModelMeta``` is a Django model (database table) that stores one version of an AI model configuration:
* which ```AiModel``` it belongs to,
* which ```LabelSet``` it uses,
* where the ```weights``` file is,
* and what ```preprocessing settings (mean/std/size/etc.)``` to use.




