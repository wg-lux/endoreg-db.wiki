## Overview

1. Stores configuration for AI models (what labels they predict, where their weights are, etc.)
2. Stores endoscopy videos and their frames
3. Runs AI inference on those frames to detect things like: (polyp,blood etc.)
4. Most of the model setup comes from YAML files, which are then loaded into the database using a management command.

## YAML configuration files (under endoreg_db/data/).

### Types of AI Models : endoreg_db/data/ai_model_type/data.yaml
* multilabel_classification
* object_detection

### Classification Labels: endoreg_db/data/ai_model_label/label/data.yaml
appendix, ileocaecalvalve, polyp, water_jet, digital_chromo_endoscopy, instrument, wound, blood, ileum, low_quality, clip, outside, diverticule, grasper, nbi, needle, snare
