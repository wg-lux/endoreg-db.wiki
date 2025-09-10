## How to run
- When the model completes training, there will be one CSV file at ```endoreg_db/EfficientNet/benchmarks```,
- Then run ``` python benchmark_report_pure.py ```
- After that, open the report in Firefox ```firefox benchmarks/report.html```

## How it looks
Saved in CSV for all different systems and models.

| model_name      | hostname | script           | split_strategy | sampler  | epochs_planned | epochs_ran | batch_size | lr     | n_train | n_val | n_test | test_macro_f1@0.5 | test_micro_f1@0.5 | test_map@0.5 | val_macro_f1_bestEpoch@0.5 | train_time_sec | gpu_count | gpu_names                     | cuda_version | torch        | python | os            | nvidia_driver | run_timestamp_iso              | git_commit | __source__                             | cpu_logical_cores | cpu_model                        | cpu_pct_end | cuda_available | cudnn | gpu_peak_allocated_mb | gpu_peak_reserved_mb | loss_fn                          | num_labels | ram_total_gb | ram_used_gb_end | run_id   | thresholds_file                                                                                   |
|-----------------|----------|------------------|----------------|----------|----------------|------------|------------|--------|---------|-------|--------|-------------------|-------------------|--------------|-----------------------------|----------------|-----------|-------------------------------|---------------|--------------|--------|---------------|---------------|---------------------------------|------------|-----------------------------------------|------------------|---------------------------------|-------------|----------------|-------|-----------------------|----------------------|-----------------------------------|------------|--------------|-----------------|----------|--------------------------------------------------------------------------------------------------|
| resnext50_32x4d | gc-08    | run_training.py  | hybrid         | weighted | 1              | 1          | 4          | 1e-05  | 11554   | 1807  | 1141   | 0.62              | 0.6702            | 0.6833       | 0.6612                      | 258            | 1         | NVIDIA GeForce RTX 3050 Laptop GPU | 12.6          | 2.7.0+cu126  | 3.12.9 | Linux 6.12.41 | 575.51.02     | 2025-09-01T09:42:58.251783+00:00 | e8489f2    | resnext50_32x4d__gc-08.csv             | 12               | 12th Gen Intel(R) Core(TM) i5-12450H | 0.8         | True           | 90501 | 765.88                | 850.0                | FocalLoss(gamma=1.5, alpha=0.25) | 11         | 16.46        | 8.62            | 1a841223 | /home/admin/Schreibtisch/production_test/endoreg-db/endoreg_db/EfficientNet/best_thresholds.json |




- **model_name** → ML model used (e.g., ResNet, EfficientNet)  
- **hostname** → computer/machine name where training ran  
- **script** → training file that executed (e.g., run_training.py)  
- **split_strategy** → how dataset was divided into train/val/test (e.g., group-wise, hybrid)  
- **sampler** → method for choosing training samples (e.g., weighted, balanced)  
- **epochs_planned** → number of training cycles intended  
- **epochs_ran** → number of training cycles actually completed  
- **batch_size** → number of samples processed at once during training  
- **lr** → learning rate, how big each training update step is  
- **n_train** → number of training samples  
- **n_val** → number of validation samples  
- **n_test** → number of testing samples  
- **test_macro_f1@0.5** → average F1 score treating all classes equally, at threshold 0.5  
- **test_micro_f1@0.5** → overall F1 score considering all predictions together, at threshold 0.5  
- **test_map@0.5** → mean average precision (mAP) at threshold 0.5  
- **val_macro_f1_bestEpoch@0.5** → best validation macro F1 score reached during training  
- **train_time_sec** → total training time in seconds  
- **gpu_count** → number of GPUs used  
- **gpu_names** → names of GPUs used (e.g., RTX 3050)  
- **cuda_version** → CUDA version for GPU computing  
- **torch** → PyTorch version used  
- **python** → Python version used  
- **os** → operating system version  
- **nvidia_driver** → NVIDIA driver version  
- **run_timestamp_iso** → exact time the training run started  
- **git_commit** → code commit ID from version control  
- **__source__** → CSV file this row came from  
- **cpu_logical_cores** → number of CPU threads/cores available  
- **cpu_model** → name of CPU (processor)  
- **cpu_pct_end** → CPU usage (%) at the end of training  
- **cuda_available** → whether a GPU (CUDA) was available (True/False)  
- **cudnn** → version of cuDNN (NVIDIA’s deep learning library)  
- **gpu_peak_allocated_mb** → peak GPU memory allocated (MB)  
- **gpu_peak_reserved_mb** → peak GPU memory reserved (MB)  
- loss_fn → loss function used (e.g., FocalLoss)  
- **num_labels** → number of output classes/labels  
- **ram_total_gb** → total system RAM (GB)  
- **ram_used_gb_end** → RAM used (GB) at the end of training  
- **run_id** → unique identifier for the run  
- **thresholds_file** → path to the saved best thresholds JSON file  
