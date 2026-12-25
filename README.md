# Fractional Physics-Informed Neural Networks for Shallow-Water Flows: Subcritical Formulation, Convergence Analysis, and Well-Balanced Conservative Extension

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Python 3.8+](https://img.shields.io/badge/python-3.8+-blue.svg)](https://www.python.org/downloads/)
[![PyTorch](https://img.shields.io/badge/PyTorch-2.0+-ee4c2c.svg)](https://pytorch.org/)

This repository contains the official PyTorch implementation accompanying the manuscript submitted to the *Journal of Computational Physics (JCP)*:
> **"Fractional Physics-Informed Neural Networks for Shallow-Water Flows: Subcritical Formulation, Convergence Analysis, and Well-Balanced Conservative Extension"**  
> **Babak Fazli Malidareh**

We propose a hybrid spectral/meshless **Fractional Physics-Informed Neural Network (fPINN)** framework to solve the fractional Shallow Water Equations (fSWE) incorporating the **fractional Laplacian operator** $(-\Delta)^{\alpha/2}$, featuring a subcritical formulation, convergence analysis, and a well-balanced conservative extension.

---

## 📌 Key Features
- **Fractional Laplacian Discretization:** Spectral evaluation of $(-\Delta)^{\alpha/2}$ integrated seamlessly with PyTorch automatic differentiation.
- **Well-Balanced & Conservative Extension:** Formulated to preserve steady states and conservation properties for shallow-water flows.
- **Reproducibility:** Scripts are organized to reproduce all numerical benchmarks (Tests 1–4) presented in the paper.
- **GPU Acceleration:** Built natively in PyTorch with CUDA support.

---

## ⚙️ Installation & Requirements

Clone this repository and install the required dependencies:

```bash
git clone [https://github.com/malidareh/fpinn-shallow-water.git](https://github.com/malidareh/fpinn-shallow-water.git)
cd fpinn-shallow-water
pip install -r requirements.txt
