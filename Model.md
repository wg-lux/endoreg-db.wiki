## PATH ```endoreg_db/utils/ai/multilabel_classification_net.py```


### 1. The model is a multi-label classifier that predicts many labels for each endoscopy frame.
* This model is built to detect multiple findings at the same time in a single endoscopy frame. 
* For example, a frame can contain polyp + instrument + blood together. 
* Unlike single-class classification, multi-label classification outputs a probability for each label independently, so you can have many “positives” per frame. **That’s why it uses multi-hot vectors(many 0/1 values, one per label.) instead of one class index.**

### 2. It uses either EfficientNetB4 or RegNetX800MF as the backbone CNN. (What decides which?)
* The backbone is chosen based on the model_type argument passed during initialization or during checkpoint loading.
* If ```model_type="EfficientNetB4"``` : it loads the EfficientNetB4 backbone.
* If ```model_type="RegNetX800MF"``` : it loads RegNetX800MF.
* The code in inference decides this automatically by reading clues from ```ModelMeta, file names, or model subtype (_infer_model_type() in video_file_ai.py)```. So the backbone used depends on what the ```ModelMeta``` describes, not random choice.

### 3. The last layer is replaced with a Linear layer equal to the number of labels.
* Backbone networks (EfficientNet/RegNet) normally output one class (e.g., ImageNet 1000 classes).
* But for our project, the model must output N labels (like 13 classes).
* So the code removes the backbone’s default final layer and replaces it with:

```
nn.Linear(in_features, number_of_labels)

```

* This means:
  * the model outputs a ```vector like [0.31, 0.82, 0.01, ...]```
  * each entry corresponds to the probability of one label.

### 4. During training, each frame has a vector of ```0/1 labels``` and ```BCEWithLogitsLoss``` is used. (Why?)

* Each frame’s ground-truth labels are stored in a vector like [1,0,1,0,0,...] meaning which labels are present.
* ```BCEWithLogitsLoss```(Binary Cross-Entropy With Logits Los) is the standard loss for multi-label classification because it treats each label as a separate binary classification problem.
* It compares predicted scores to the real 0/1 values and calculates how wrong the model is for each label.
* The output is one scalar number that tells how well the model fits that batch.

### 5. Training step = forward -> compute loss -> convert predictions to 0/1. 
* Training does three things:
  * Runs a forward pass to get raw predictions.
  * Computes BCE loss to train the weights.
  * Converts the logits to probabilities and then to 0/1 (threshold 0.5) for logging accuracy-like metrics.

This gives the model a sense of how often it gets labels correct during training, but the 0/1 conversion is only used for metrics, not for training gradients.

### 6. Validation step collects predictions and calculates precision/recall/F1.
* During validation, predictions from all batches are collected. At the end of each validation epoch, it computes:
  * micro precision/recall/F1
  * macro precision/recall/F1
  * per-label F1 scores
* These metrics show how good the model is at each label and overall.
* This helps track the model’s performance during training.

### 7. Optimizer is SGD(Stochastic Gradient Descent)), scheduler is CosineAnnealingWarmRestarts(learning rate scheduler).
  * **SGD** is the algorithm that updates the model’s weights during training so it becomes more accurate..
  * **CosineAnnealingWarmRestarts** slowly lowers the learning rate in a cosine shape and occasionally resets it to help the model escape bad solutions and learn better
    * too high : model jumps around and never improves
    * too low : model gets stuck and learns very slowly

* The optimizer updates the model weights using SGD, which is simple and stable.
* The LR scheduler slowly reduces and restarts the learning rate in a cosine pattern, which helps the model escape bad minima and improve final accuracy.
* This combination is common for large CNNs.

### 8. Weights are saved as .safetensors (safer + faster than .pt).

* The safetensors format loads faster and does not allow code execution, making it safer.
* Your model checkpoints are saved using this format so inference is faster and safer.
* This is the format downloaded from Hugging Face and used during inference.

### 9. During inference, the model is rebuilt and .safetensors weights are loaded.

* The inference pipeline rebuilds the model architecture (EfficientNet or RegNet) according to ModelMeta, then loads the checkpoint weights using the ```load_from_checkpoint``` method.
* This restores the exact model used during training.
* Nothing is trained at this stage; the model only predicts.

### 10. The video pipeline sends all extracted frames through this model to get predictions.

* The prediction code runs inside video_file_ai._predict_video_pipeline.
* It extracts frames, loads them into an inference dataset, and feeds them into the classifier.
* Each frame returns a dictionary like:

{"polyp": 0.83, "outside": 0.02, "blood": 0.41, ...}

### 11. Predictions are smoothed, thresholded, and merged into frame sequences.

* code applies:

  * smoothing (to remove frame noise)
  * thresholding (to convert probabilities into 0/1)
  * sequence finding (e.g., polyp from frame 230 to 290)

* This final output is used to create LabelVideoSegments in the database.

