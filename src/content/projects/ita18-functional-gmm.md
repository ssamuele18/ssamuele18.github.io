---
title: "Functional extension of the ITA18 Ground Motion Model"
summary: "Extending the SOTA model used by Italian seismologists to the functional domain, with bootstrap confidence intervals for the covariates of the continuous-time model."
date: 2024-02-15
kind: University
stack: [R, Matlab]
tags: [Functional data analysis, Bootstrap, Seismology]
---

## The problem

ITA18 is the discrete-time Ground Motion Model used by Italian seismologists. This project extends it to the functional domain with improved functional regression techniques, focusing on bootstrap confidence intervals for the covariates of the continuous-time model: insight that matters for seismologists and, ultimately, for the safety of buildings.

## What I did

Here is the model definition
$$
F_m(M_w; T) = f_j(T) \cdot \text{SoF}_j + 
\begin{cases} 
b_1(T)(M_w - M_h) & \text{if } M_w \le M_h \\ 
b_2(T)(M_w - M_h) & \text{if } M_w > M_h 
\end{cases}
\qquad j = 1, 2, 3
$$

$$
F_d(M_w, D; T) = \left[ c_1(T)(M_w - M_{\text{ref}}) + c_2(T) \right] \log_{10}(D) + c_3(T)D
$$

$$
F_s(V_{S30}; T) = k(T) \log \left( \frac{V_0}{800} \right)
$$

Additionally, a spatial-functional Freedman and Lane permutation scheme was adopted to test for the covariates to be included in the model. 

## Results

The analysis has shown the potential benefits in considering the spectral acceleration as a continuous variable, enhancing the power of prediction and explainability. Moreover, the covariate SoF can be removed from the functional ITA18 model, since the obtained errors of the reduced model are indeed lower when compared to the first one.