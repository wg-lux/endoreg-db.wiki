### Overview
* YAML files define AI models, label sets, and metadata.
* A management command reads these YAMLs and populates the database.
* ModelMeta objects describe specific AI model versions (weights, input size, normalization, labelsets).
* VideoFile represents endoscopy videos, handles frames, and calls an AI prediction pipeline.
* The prediction pipeline loads weights (local or Hugging Face), runs a multilabel classifier on frames, then post-processes predictions into time intervals per label.



### File: endoreg-db/endoreg_db/data/ai_model/data.yaml
* Have only one AiModel entry

### File: endoreg_db/models/metadata/model_meta.py
* This defines the database representation of one model version configuration.

### File: endoreg_db/models/metadata/model_meta_logic.py
* model_meta_logic – how ModelMeta is created & used
