# NTIRE 2026 Nighttime Image Dehazing Challenge – crivoic

This repository contains the code and model files for our submission to the **NTIRE 2026 Nighttime Image Dehazing Challenge** at the **NTIRE Workshop, CVPR 2026**.

## Team
**Team name:** crivoic  
**Authors:** Carla Crivoi, Anamaria Radoi

## Challenge
Nighttime image dehazing aims to restore clear and visually faithful images captured under low-light conditions affected by haze, glow, and artificial illumination.

The official evaluation metrics are: **PSNR**, **SSIM**, **LPIPS**.

## Method overview
Our solution is based on the official **Restormer** architecture:
- Repository: `https://github.com/swz30/Restormer/tree/main`

We use the Restormer backbone and fine-tune it for nighttime image dehazing using:
- Charbonnier loss
- frequency-domain loss
- Sobel edge loss
- perceptual loss
- bright-region preservation loss

We also use synthetic haze augmentation, gamma augmentation, white-background augmentation, tiled inference with overlap, test-time augmentation (TTA).

## To run:

1. Open `train_evaluate.ipynb`.
2. Update all paths in the `CFG` class.
3. Set `pretrained` to the correct checkpoint.
4. Set `test_input_dir` to the folder containing the images to be restored.
5. Run all notebook cells in order.
6. The restored images will be saved in `result_dir`, and the zip archive will be created automatically at `result_zip`.

