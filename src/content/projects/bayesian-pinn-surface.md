---
title: "Surrogate Bayesian Physics-Informed Neural Network for surface reconstruction"
summary: "A surrogate model that gives a fast yet accurate estimate of a surface over the whole domain from a handful of sparse data points (median MSE 4%)."
date: 2024-04-15
kind: University
stack: [Python, PyTorch, Git]
tags: [PINN, Bayesian deep learning, Surrogate modelling]
---

## The problem

This project focuses on improving the diagnosis of atrial fibrillation by generating electro-anatomical activation maps of cardiac tissue. Current methods involve interpolating sparse data points collected from catheters through femoral venous access. Understanding the unique atrial conduction properties of individuals is essential for identifying factors contributing to arrhythmias, predicting potential pathways, and tailoring treatment strategies. A key metric in evaluating the myocardial substrate is atrial conduction velocity (CV), which indicates the speed and direction of the electrical wavefront as it moves through the myocardium. The goal of this work is to enhance diagnostic reliability for atrial fibrillation patients and determine if tissue ablation is the appropriate treatment.

## What I did

The mathematical framework allows radial basis functions (RBFs) to link conduction velocity (CV) with cellular activation times (ATs) as the wavefront propagates. Selecting thin-plate splines as the interpolation kernel yields a differentiable estimate of the AT surface, from which CV can be numerically computed as:
$$\text{CV}(x,y) = \frac{1}{\|\nabla t_{\text{AT}}(x,y)\|_2 + \epsilon}$$

The second task is to estimate an unknown parameter vector $\boldsymbol{\mu}$, which comprises the fiber angle, the anisotropy ratio, and the activation starting point. Incorporating physical constraints directly into the neural network's training loss function ensures accurate reconstruction even near the domain boundaries:
$$J(\boldsymbol{\mu}) = \sum_{i=1}^{N} \|t_i - \text{PINN}(\mathbf{x}_i; \boldsymbol{\mu})\|_2^2 + R_P^2 + R_B^2 + R_I^2 + \lambda \|\mathbf{w}\|_2^2$$
Furthermore, prior distributions for the parameters are incorporated and updated at every epoch.

Finally, we define a surrogate model based on Polynomial Chaos Expansion (PCE) to predict activation times for a new patient, given an encoded field representation derived from 100 patients and 20 measurements from the new subject. This prediction is embedded within the loss function of an optimization routine to identify the optimal values of the five principal components (PCs). These components are subsequently fed into the inverse PCA transformation to reconstruct the full velocity field for the new patient.

## Results

To remain within the physical boundaries of the phenomenon, smoothing terms were added to the time interpolation. Even after relaxing the assumption of exact interpolation, the results remained accurate enough to confirm the effectiveness of this approach. Furthermore, a Bayesian Physics-Informed Neural Network (B-PINN) was employed as a surrogate model: from sparse observations, it rapidly reconstructs the entire domain surface with high accuracy, achieving a median MSE of 4%.