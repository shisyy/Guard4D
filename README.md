# Guard4D

Official implementation of:

> **Guard4D: Robust Watermarking for 4D Gaussian Splatting via Decoupled Decoding**  
> Yingying Shi, Zhong Zhou, Bin Zhou  
> Accepted by **IJCAI 2026**

---

## Introduction

Guard4D is a robust watermarking framework designed for **4D Gaussian Splatting (4DGS)**.

It embeds binary copyright messages into dynamic 4D Gaussian representations by optimizing compact spherical-harmonic offsets while preserving rendering fidelity.

To improve watermark extraction robustness from rendered multi-view video clips, Guard4D introduces a **Temporal Modeling and Semantic Decoupling (TMSD)** module that aggregates temporal watermark evidence and suppresses semantic interference.

---

## Pipeline

<p align="center">
  <img src="assets/pipeline.png" width="90%">
</p>

---

## Features

- Robust watermark embedding for dynamic 4DGS assets
- Watermark extraction from rendered multi-view video clips
- Temporal modeling for stable clip-level decoding
- Semantic decoupling for suppressing scene-content interference
- High rendering fidelity with minimal visual degradation

---

## TODO

- [ ] Release training and inference code
- [ ] Release pretrained models
- [ ] Release evaluation scripts
- [ ] Release demo examples

---

## Installation

```bash
git clone https://github.com/shisyy/Guard4D.git
cd Guard4D

conda create -n guard4d python=3.10
conda activate guard4d

pip install -r requirements.txt
```

---

## Dataset

We evaluate Guard4D on the following datasets:

- D-NeRF
- HyperNeRF

Please follow the official dataset instructions for preprocessing and organization.

---

## Training

### 1. Pre-train Message Decoder

```bash
bash scripts/train_decoder.sh
```

### 2. Embed Watermark into 4DGS

```bash
bash scripts/embed_watermark.sh
```

### 3. Extract Watermark from Rendered Clips

```bash
bash scripts/extract_watermark.sh
```

---

## Citation

If you find this work useful, please consider citing:

```bibtex
@inproceedings{shi2026guard4d,
  title={Guard4D: Robust Watermarking for 4D Gaussian Splatting via Decoupled Decoding},
  author={Shi, Yingying and Zhou, Zhong and Zhou, Bin},
  booktitle={Proceedings of the International Joint Conference on Artificial Intelligence (IJCAI)},
  year={2026}
}
```

---

## Acknowledgements

This project builds upon several excellent open-source projects in neural rendering, Gaussian splatting, and neural watermarking.

---

## Contact

For questions or collaborations, please contact:

Yingying Shi  
Beihang University  
Email: yyshi@buaa.edu.cn
