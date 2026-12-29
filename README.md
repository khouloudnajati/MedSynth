# MedSynth — Medical Image Generation with AI

## Project Overview

MedSynth is a Generative AI project focused on controlled synthetic medical image generation to address class imbalance in dermatological datasets.

The project explores two conditional generative architectures: Conditional Variational Autoencoder (CVAE) and Conditional Generative Adversarial Network (cGAN).

## Objectives

- Generate synthetic medical images.
- Address class imbalance in medical datasets.
- Generate images conditioned on specific disease classes.
- Compare CVAE and cGAN architectures.
- Evaluate the impact of synthetic data on image classification.

## Dataset

The project uses DermaMNIST, derived from the HAM10000 dataset.

| Parameter | Value |
|---|---|
| Total images | 10,015 |
| Training images | 7,007 |
| Validation images | 1,003 |
| Testing images | 2,005 |
| Number of classes | 7 |
| Image resolution | 64 × 64 |
| Color format | RGB |

## Model Architectures

### Conditional Variational Autoencoder (CVAE)

- Conditional encoder and decoder.
- Latent dimension: 128.
- Reparameterization trick.
- L1 reconstruction loss and KL divergence.
- Adam optimizer.

### Conditional Generative Adversarial Network (cGAN)

- Conditional generator and discriminator.
- Class embeddings.
- Transposed convolutions.
- Spectral normalization.
- Hinge Loss.
- Adam optimizer.

## Training Configuration

| Parameter | CVAE | cGAN |
|---|---|---|
| Training samples | 2,000 | 1,500 |
| Epochs | 2 | 6 |
| Batch size | 128 | 32 |
| Latent dimension | 128 | 128 |
| Learning rate | 0.001 | 0.0003 |
| Optimizer | Adam | Adam |
| Random seed | 0 | 0 |
| Device | CPU | CPU |

## Technologies

- Python
- PyTorch
- Torchvision
- NumPy
- Pandas
- Matplotlib
- Jupyter Notebook
- Deep Learning
- Generative AI
- Computer Vision

## Project Workflow

1. Dataset exploration and analysis.
2. Image preprocessing and normalization.
3. Class imbalance analysis.
4. CVAE training.
5. cGAN training.
6. Conditional synthetic image generation.
7. Model evaluation and comparison.
8. Evaluation of synthetic data augmentation.

## Repository Structure

- `data/` — Dataset directory.
- `medsynth/` — Main project implementation.
- `test_and_run_all.py` — Testing and execution script.
- `update_notebooks.py` — Notebook update script.

## Getting Started

Clone the repository:

`git clone https://github.com/khouloudnajati/MedSynth.git`

Navigate to the project directory:

`cd MedSynth`

## Application Areas

- Artificial Intelligence in Healthcare
- Medical Image Analysis
- Synthetic Data Generation
- Data Augmentation
- Imbalanced Dataset Learning
- Computer Vision

## Limitations

- Limited computational resources.
- Reduced training dataset size.
- Limited number of training epochs.
- Further evaluation is required to assess synthetic image quality and clinical relevance.

## Authors

- [Khouloud Najati](https://github.com/khouloudnajati)
- [Yasmine Ayat](https://github.com/Yasmineayat)

**Institution:** École Marocaine des Sciences de l'Ingénieur (EMSI), Rabat.

**Specialization:** Artificial Intelligence & Data Science.

**Academic Year:** 2026–2027.

## Disclaimer

This project was developed for academic and research purposes only. Generated medical images are not intended for clinical diagnosis or medical decision-making.
