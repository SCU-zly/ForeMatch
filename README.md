# ForeMatch: Rethinking Foreground Consistency for Efficient Semi-Supervised 3D Medical Image Segmentation

**[Submitted to Medical Image Analysis (MedIA)]**

This repository is the official implementation of **ForeMatch**, a parameter-efficient framework designed for robust semi-supervised 3D medical image segmentation.

## 🚀 Status: Coming Soon
**The full source code, training scripts, and pretrained models will be made publicly available in this repository immediately upon the acceptance of the paper.**

We are currently finalizing the documentation and code cleanup to ensuring reproducibility. Please **Star** 🌟 and **Watch** 👀 this repository to stay updated!

## 📝 Abstract
Consistency regularization is widely adopted in semi-supervised medical image segmentation for its efficiency. However, in 3D medical images, consistency constraints are frequently driven by visually salient yet anatomically irrelevant regions (e.g., background textures), resulting in ambiguous supervision. 

To mitigate this, we propose **ForeMatch**, which enforces foreground-consistent learning without introducing additional learnable components:
1.  **Region Selection Strategy (RSS):** A parameter-free input-level strategy that samples partially overlapping sub-volumes with distinguishable background statistics to disentangle foregrounds from background contexts.
2.  **Adaptive Spectral Dropout (ASDrop):** A feature-level mechanism that modulates feature perturbations based on spectral entropy, suppressing redundant textures while preserving discriminative foreground cues.

## ✨ Key Features
* **Parameter-Efficient:** Achieves SOTA performance without introducing any extra learnable modules (MLPs, auxiliary heads) compared to the backbone.
* **Plug-and-Play:** Can be easily integrated into standard 3D backbones (e.g., V-Net, 3D U-Net).
* **Robustness:** Verified on three public benchmarks (**Pancreas-CT**, **LA-MRI**, **BraTS19**) with significant improvements in boundary quality (95HD).

## 📅 Dataset
The code supports the following public datasets:
* [Pancreas-CT (TCIA)](https://wiki.cancerimagingarchive.net/display/Public/Pancreas-CT)
* [Left Atrium (LA) Benchmark](http://atrialsegmentation2018.cardiacatlas.org/)
* [BraTS 2019](https://www.med.upenn.edu/cbica/brats2019/data.html)

## 📧 Contact
For any questions regarding the paper or code, please feel free to open an issue or contact the authors.

---
*If you find this work helpful, please consider citing our paper once it is published.*
