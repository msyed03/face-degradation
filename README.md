# Face Degradation

This project evaluates how blur, JPEG compression, resolution reduction, and illumination changes affect face identification performance and open-set security.

The experiments use LFW and a pretrained ArcFace compatible InsightFace model. Each identity has three clean gallery images and two probe images. Probe images are evaluated under clean and degraded conditions. The project also evaluates unknown identities and attacker-controlled severe image degradation.

## Setup

Install the required packages:
```
pip install insightface onnxruntime opencv-python scikit-learn pandas matplotlib seaborn tqdm
```

## Dataset

LFW is available at:

https://vis-www.cs.umass.edu/lfw/ (Currently Down)

Its mirror is available at https://www.kaggle.com/datasets/jessicali9530/lfw-dataset

The LFW dataset is downloaded through scikit-learn. The InsightFace model downloads automatically when needed.


## Running the Project

Run the notebooks in numerical order:

1. 01_dataset_eda.ipynb
2. 02_gallery_probe_protocol.ipynb
3. 03_baseline_identification.ipynb
4. 04_arcface_baseline.ipynb
5. 05_degradation_pipeline.ipynb
6. 06_degradation_experiments.ipynb
7. 07_failure_analysis.ipynb
8. 08_open_set_aligned_evaluation.ipynb
9. 09_capture_degradation_attack.ipynb
10. 10_final_validation_efficiency.ipynb

The `results/` folder contains the tables, plots, and summaries reported in the paper.

## Repository

https://github.com/msyed03/face-degradation
