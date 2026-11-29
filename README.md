
# SpectraMoE-MambaNet

### A Lightweight Spectral-Spatial Mamba Network with Adaptive Expert Routing for Medical Image Segmentation

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)
![CUDA](https://img.shields.io/badge/CUDA-76B900?style=for-the-badge&logo=nvidia&logoColor=white)
![Research](https://img.shields.io/badge/Project-Academic_Research-blue?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Ongoing-orange?style=for-the-badge)

---

## 📖 Overview

**SpectraMoE-MambaNet** is a lightweight deep learning 
framework for medical image segmentation that integrates 
spectral-spatial feature learning with adaptive expert 
routing within a Vision Mamba architecture.

The framework is designed to address the trade-off between 
segmentation accuracy, computational complexity, and 
precise boundary representation in medical imaging.

By integrating spectral-spatial modeling, state-space 
learning, mixture-of-experts routing, and adaptive feature 
fusion, the proposed architecture aims to provide accurate 
and computationally efficient segmentation across diverse 
medical imaging domains.

---

## 📊 Research at a Glance

| Attribute | Specification |
|:---|:---:|
| Model Parameters | 1.77 Million |
| Computational Complexity | 1.26 GFLOPs |
| Public Benchmark Datasets | 4 |
| Segmentation Tasks | 5 |
| Medical Imaging Domains | 3 |
| Input Resolution | 256 × 256 |
| Deep Learning Framework | PyTorch |
| Research Area | Medical Image Segmentation |

*GFLOPs represent analytically estimated computational complexity.*

---

## 🚀 Key Research Contributions

- **Lightweight Architecture:** Designed to balance 
  segmentation performance and computational efficiency.

- **Spectral-Spatial Learning:** Integrates spectral and 
  spatial information for enhanced feature representation.

- **Adaptive Expert Routing:** Incorporates a 
  Mixture-of-Experts mechanism within the Mamba decoder.

- **Adaptive Feature Fusion:** Facilitates multi-scale 
  feature integration and segmentation boundary refinement.

- **Multi-Domain Evaluation:** Investigates model 
  effectiveness across five segmentation tasks in three 
  medical imaging domains.

---

## 🧠 Proposed Architecture

SpectraMoE-MambaNet incorporates four principal 
architectural components:

| Component | Function |
|:---|:---|
| S²KAM | Spectral-spatial feature encoding |
| MoE-M²Net | Mamba-based decoding with adaptive expert routing |
| AMF | Adaptive multi-scale feature fusion |
| CGA | Gated skip connections and feature refinement |

### Architecture Diagram

> The detailed architectural diagram will be included 
> in a subsequent repository update.

---

## 🗂️ Benchmark Datasets

The experimental framework covers four publicly available 
benchmark datasets across five segmentation tasks.

| Dataset | Imaging Domain | Segmentation Task |
|:---|:---|:---|
| PH2 | Dermoscopy | Skin Lesion Segmentation |
| ISIC2017 | Dermoscopy | Skin Lesion Segmentation |
| DSB2018 | Microscopy | Nuclei Segmentation |
| Sunnybrook | Cardiac MRI | Endocardium Segmentation |
| Sunnybrook | Cardiac MRI | Epicardium Segmentation |

---

## 🎯 Research Objectives

1. Develop a lightweight Vision Mamba-based medical image 
   segmentation framework that balances segmentation 
   accuracy and computational efficiency.

2. Enhance spectral-spatial feature representation, 
   adaptive expert routing, multi-scale feature fusion, 
   and segmentation boundary refinement.

3. Evaluate segmentation performance and computational 
   efficiency across multiple benchmark datasets through 
   comparative experiments and ablation studies.

---

## 🔬 Experimental Evaluation

The experimental investigation includes:

- Multi-domain medical image segmentation
- Comparative analysis with benchmark architectures
- Quantitative performance evaluation
- Qualitative segmentation visualization
- Architectural ablation studies
- Model complexity and efficiency analysis
- Segmentation boundary analysis

Detailed experimental results, training configurations, 
and reproducibility instructions will be included following 
the completion and verification of the experiments.

---

## 🛠️ Technologies and Tools

- Python
- PyTorch
- CUDA
- Vision Mamba
- State Space Models (SSMs)
- Mixture of Experts (MoE)
- OpenCV
- NumPy
- Albumentations
- Scikit-learn
- Matplotlib
- Kaggle GPU Environment

---

## 📁 Planned Repository Structure

```text
SpectraMoE-MambaNet/
├── models/
├── datasets/
├── configs/
├── notebooks/
├── baselines/
├── experiments/
├── ablation/
├── results/
├── figures/
├── utils/
├── train.py
├── evaluate.py
├── requirements.txt
└── README.md
```

The repository structure will be updated according to 
the finalized implementation.

---

## 🎓 Academic Information

| Information | Details |
|:---|:---|
| Project Type | Research-Based Final Year Development Project |
| Program | B.Sc. in Computer Science and Engineering |
| Department | Computer Science and Engineering |
| Faculty | Faculty of Science and Information Technology |
| University | Daffodil International University |
| Country | Bangladesh |
| Academic Year | 2026–2027 |

### Research Supervisor

**Prof. Dr. Md. Fokhray Hossain**  
Professor, Department of Computer Science and Engineering  
Daffodil International University, Bangladesh

---

## 📌 Project Status

This repository is part of an ongoing undergraduate 
research project focusing on computationally efficient 
medical image segmentation.

The complete implementation, experimental results, 
model checkpoints, and research documentation will be 
updated in accordance with the research progress and 
publication requirements.

---

## 📚 Citation

Citation information will be available following 
the formal publication of the research.

---

## 📬 Contact

**Md. Bilayet Hossain**  
Department of Computer Science and Engineering  
Daffodil International University, Bangladesh

- Email: hossain15-5821@diu.edu.bd
- GitHub: [bilayet5821](https://github.com/bilayet5821)
- Portfolio: [Personal Website](https://bilayet5821.github.io/bilayet-portfolio/)

---

<div align="center">

### Advancing Efficient and Reliable AI for Medical Imaging

**SpectraMoE-MambaNet | Academic Research Project**

Daffodil International University, Bangladesh

</div>
