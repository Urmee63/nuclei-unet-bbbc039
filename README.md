# Nuclei U-Net Segmentation on BBBC039 (CPU Baseline)

This mini-project demonstrates an end-to-end microscopy segmentation workflow using Python and PyTorch. The goal is **binary cell nuclei segmentation** (nucleus vs background) on the public **BBBC039** dataset using a lightweight **U-Net** trained on small patches for CPU-friendly training.

It emphasizes a clean, reproducible workflow: deterministic patch sampling, **image-level train/validation split** (to avoid patch leakage), qualitative visual checks, and model checkpoint saving.

The repository includes a Jupyter notebook for step-by-step exploration and reproducible execution.

## What it does
- Loads BBBC039 microscopy images (`.tif`) and nucleus masks (`.png`)
- Converts RGBA instance masks into a clean **binary nucleus mask**
- Builds a **reproducible patch index** using foreground-aware + coverage-diverse sampling
- Trains a small **U-Net** on 128×128 patches (CPU-friendly)
- - Splits train/validation **by image** (160 train images / 40 validation images) to avoid inflated validation scores
- Saves:
  - qualitative predictions to `figures/`
  - training curve to `figures/`
  - trained model checkpoint to `models/`

## How to run
### 1. Clone the repo
```bash
git clone https://github.com/Urmee63/nuclei-unet-bbbc039.git
cd nuclei-unet-bbbc039
```

### 2. Download and place data
Download BBBC039 and place it into:
```bash
data/bbbc039/images # *.tif
data/bbbc039/masks  # *.png
```
The dataset is not included in this repo and should be gitignored.

### 3. Install dependencies and execute
Create/activate your environment, then install:
```bash
pip install -r requirements-min.txt
```

Open and run the notebook top-to-bottom:
- nuclei-unet-bbbc039.ipynb

## Results
- Qualitative example — input vs ground truth vs prediction
- Training curve (loss + Dice)
- Metrics (image-level split)

Validation split is performed by image (160 train images / 40 validation images), preventing patch leakage.
- Epoch 1: Dice (val) = 0.9691
- Epoch 2: Dice (val) = 0.9691
- Patch size: 128×128
- Model: UNetSmall (base=16)
- Training: 2 epochs, CPU

Training uses foreground-aware, coverage-diverse patch sampling (saved patch index). 
The trained model checkpoint is saved to:
- models/unet_small_bbbc039_ps128.pt

## Notes
- Patch sampling is deterministic and saved as a patch index under data/bbbc039/
- This baseline performs binary segmentation. Instance separation (splitting touching nuclei) can be added later via boundary prediction + watershed.
---