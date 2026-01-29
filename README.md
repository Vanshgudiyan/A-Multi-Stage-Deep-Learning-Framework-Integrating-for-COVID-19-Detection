🫁 COVID-19 Detection from Chest X-rays using CNN, SSL, and GAN

This repository presents a three-phase deep learning framework for automated COVID-19 diagnosis from chest X-ray images. The project progressively improves classification performance by integrating Convolutional Neural Networks (CNN), Self-Supervised Learning (SSL), and Generative Adversarial Networks (GAN) to address challenges such as limited labeled data and class imbalance.

📌 Project Overview

Early and accurate diagnosis of COVID-19 is crucial for effective clinical decision-making. While RT-PCR tests are considered the gold standard, they are often time-consuming and resource-intensive. Chest X-ray imaging provides a fast and widely available alternative, but manual interpretation is prone to errors due to overlapping radiological patterns with other lung diseases.

This project proposes a multi-stage deep learning pipeline that enhances diagnostic accuracy by:

Leveraging supervised CNN models

Learning robust feature representations using self-supervised learning

Generating synthetic COVID-19 images using GANs to balance the dataset
🧠 Proposed Methodology

The methodology is divided into three main stages:

Stage 1: Baseline CNN (ResNet)

Trained on a merged dataset of 63,849 chest X-ray images

Classes: COVID-19, Normal, Pneumonia

Achieved 91% accuracy

Stage 2: Self-Supervised Learning (SSL)

Used a contrastive learning framework (SimCLR)

Encoder pretrained on unlabeled data and fine-tuned on labeled samples

Improved accuracy to 95%

Stage 3: GAN-Augmented SSL

Trained a DCGAN on COVID-19 images

Generated 8,000 synthetic COVID-19 X-rays

📊 Dataset Description
The dataset was created by merging 8 publicly available chest X-ray repositories.
Final Dataset Statistics (Before GAN)
Total Images: 63,849
COVID-19: 19,776
Normal: 24,274
Pneumonia: 19,799
After GAN Augmentation
Total Images: 71,849
COVID-19: 27,776
Normal: 24,274
Pneumonia: 19,799
⚙️ Experimental Setup
Framework: PyTorch
Language: Python 3
Image Size: 224 × 224
Optimizer: Adam
Loss Function: Cross-Entropy Loss
Batch Size: 32
Evaluation Metrics: Accuracy, Precision, Recall, F1-Score, Confusion Matrix

Hardware: NVIDIA GPU (gpu T4)
Results Summary
Model	Accuracy
Baseline CNN (ResNet)	91%
SSL (SimCLR Fine-Tuned)	95%
SSL + GAN (DCGAN Augmented)	98%

Expanded dataset to 71,849 images

Retrained SSL model achieved 98% accuracy
