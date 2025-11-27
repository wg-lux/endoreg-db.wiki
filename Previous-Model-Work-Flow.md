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

```ModelMeta: image_multilabel_classification_colonoscopy_default (v1) _for_ image_multilabel_classification_colonoscopy_default```


#### Important fields

| Field       | Type / Example                                            | Description                                                                                         |
|------------|-----------------------------------------------------------|-----------------------------------------------------------------------------------------------------|
| `name`     | e.g. `"image_multilabel_classification_colonoscopy_default"` | Logical name of this model metadata set (not the HF ID, but your internal model/meta name).        |
| `version`  | e.g. `"1"`, `"2"`, `"2a"`                                 | Version identifier for this metadata configuration. Multiple versions can exist for the same model. |
| `model`    | FK to `AiModel`                                           | Points to the **base AI model** this metadata belongs to (e.g. the colonoscopy classifier).        |
| `labelset` | FK to `LabelSet`                                          | Points to the **set of labels** this model predicts (e.g. polyp, outside, low_quality, …).         |
| `activation` | `"sigmoid"`, `"softmax"`, `"none"`                      | Name of the **output activation** to apply on the model logits during inference.                   |
| `weights`  | FileField → `.safetensors` / `.pth` / `.pt` in `WEIGHTS_DIR` | File path (relative to storage) of the **model weights** file used for this version.               |
| `mean`     | String, e.g. `"0.485,0.456,0.406"`                        | Comma-separated **mean** values used for input normalization.                                      |
| `std`      | String, e.g. `"0.229,0.224,0.225"`                        | Comma-separated **standard deviation** values used for input normalization.                        |
| `size_x`   | Integer (e.g. `716`)                                      | Expected input **image width** for the model.                                                       |
| `size_y`   | Integer (e.g. `716`)                                      | Expected input **image height** for the model.                                                      |
| `axes`     | e.g. `"CHW"` or `"2,0,1"`                                 | Desired axis order for tensors; can be symbolic or numeric, later parsed to `[int, int, int]`.     |
| `batchsize` | Integer (e.g. `16`)                                      | Default **batch size** to use during inference.                                                     |
| `num_workers` | Integer (e.g. `0`)                                     | Default number of **data loader workers** to use during inference.                                  |

---

### Manager

**Class:** `ModelMetaManager`

| Method                                                                 | Description                                                                                                                |
|------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------|
| `get_by_natural_key(name, version, model_name)`                        | Returns a `ModelMeta` by its **natural key**: `(name, version, AiModel.name)`. Used by the YAML loader / serialization.   |

---

### Helper methods (all delegate to `model_meta_logic.py`)

These methods are defined on the `ModelMeta` class but **call into** `endoreg_db/models/metadata/model_meta_logic.py` for the actual behavior.

| Method                                                                                     | Purpose                                                                                                                     |
|-------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------|
| `ModelMeta.create_from_file(meta_name, model_name, labelset_name, weights_file, ...)`     | Create or update a `ModelMeta` **from a local weights file** (handles versions, labelsets, copying weights, etc.).         |
| `ModelMeta.setup_default_from_huggingface(model_id=..., labelset_name=None, ...)`         | Create a `ModelMeta` by **downloading weights from Hugging Face** and auto-filling config.                                  |
| `ModelMeta.get_latest_version_number(meta_name, model_name)`                              | Returns highest **integer version** for a given `(meta_name, model_name)` pair.                                            |
| `ModelMeta.get_activation_function(activation_name)` (static)                              | Returns the corresponding **PyTorch activation** (`Sigmoid`, `Softmax(dim=1)`, or `Identity`).                              |
| `model_meta.get_inference_dataset_config()`                                               | Returns a dict with **`mean` / `std` / `size_x` / `size_y` / `axes`**, ready to configure the inference dataset.           |
| `model_meta.get_config_dict()`                                                            | Returns **all important config fields** (name, version, model_name, labelset_name, weights_path, mean/std, size, axes, …). |
| `ModelMeta.get_by_name_version(meta_name, model_name, version=None)`                      | Returns a specific `ModelMeta` by name + model + version, or **latest** if `version` is `None`.                            |
| `ModelMeta.get_latest(meta_name, model_name)`                                             | Shortcut that returns the **latest** `ModelMeta` for a given name + model, via the logic function.                         |

>  Summary:  
> `ModelMeta` defines the **data structure** (fields + methods), and simply forwards most of the real work (versioning, HF download, config parsing, etc.) to the functions in `model_meta_logic.py`.


### endoreg_db/models/metadata/model_meta_logic.py
* This file contains the logic used by ModelMeta, not the DB fields.
* It handles versioning, creating metadata from weights files, turning strings into numeric config, and optional Hugging Face setup.

#### Function Summary

| Function Name | Summary |
|--------------|---------|
| **get_latest_version_number_logic(cls, meta_name, model_name)** | Reads all ModelMeta entries with the same meta_name + model. Extracts version strings, converts numeric ones to integers, ignores non-numeric versions, and returns the highest version number. Used to auto-assign next version. |
| **create_from_file_logic(cls, meta_name, model_name, labelset_name, weights_file, ...)** | Main function that creates or updates a ModelMeta entry using a *local* weights file. Handles: finding AiModel, finding LabelSet, determining version, copying the weights file into WEIGHTS_DIR, setting activation/mean/std/size/axes, saving metadata, and updating AiModel.active_meta. Registers a new model version. |
| **setup_default_from_huggingface_logic(cls, model_id, labelset_name, ...)** | Creates a ModelMeta by downloading weights from Hugging Face. Steps: infer defaults using `infer_default_model_meta_from_hf`, download `.safetensors` using `hf_hub_download`, get/create AiModel and LabelSet, then call `create_from_file_logic` to register the model. This is how the HF segmentation model is created. |
| **infer_default_model_meta_from_hf(model_id)** | Reads model info/tags from Hugging Face. Automatically infers: activation (sigmoid/softmax), normalization (mean/std), input size, internal model name, and description. Provides default metadata for HF model creation. |
| **get_activation_function_logic(activation_name)** | Returns the correct PyTorch activation layer: `"sigmoid"` → `nn.Sigmoid()`, `"softmax"` → `nn.Softmax(dim=1)`, `"none"` → `nn.Identity()`. Used during inference model construction. |
| **get_inference_dataset_config_logic(model_meta)** | Returns preprocessing configuration for inference: `{ mean[], std[], size_x, size_y, axes[] }`. Converts stored strings into usable lists and normalizes axis formats (“CHW” or “2,0,1”). Used by inference dataloader. |
| **get_config_dict_logic(model_meta)** | Returns a complete dictionary of all configuration values: name, version, model name, labelset name, activation, weights path, mean/std, sizes, axes, batchsize, num_workers, description. Useful for debugging or API responses. |
| **get_model_meta_by_name_version_logic(cls, meta_name, model_name, version)** | Retrieves a specific ModelMeta based on name + model + version. If version is `None`, automatically returns the *latest* version (ordered by date_created). |

#### Model A – classification

