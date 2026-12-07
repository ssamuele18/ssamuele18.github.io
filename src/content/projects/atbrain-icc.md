---
title: "Modelling Activation Times for Pathological Seizures in Brain Tissues"
summary: "Simulating how electrical activation spreads through brain tissue during a seizure, and predicting activation times on a graph-based representation of the domain."
date: 2024-06-28
kind: University
stack: [Python, C++]
tags: [Graph ML, Simulation]
---

## The problem

During a pathological seizure, an activation front travels through the brain tissue. Knowing *when* each region activates helps locate *where* the seizure starts. A full numerical simulation, however, is too slow to run repeatedly when you need quick answers. 

## What I did

My teammates and I produced activation-time maps with a C++ numerical solver on the tissue mesh. Then we treated the mesh as a graph and trained a graph-based model in Python to predict the activation times from the tissue properties and the starting point. Different kinds of mesh were used and properly treated as a separate learning problem. We also played with the anisotropy matrix $I$, after proper parameterization, that defined the elliptical shape of the wavefront.

## Results

The learned model approximates the simulator's activation maps at a fraction of the cost, which makes many quick "what if" scenarios affordable. That's the power of surrogate modelling. The range that the anisotropy matrix's parameters could assume $I(\theta)$ was also proved to be coherent with modern studies in the literature about brain seizures (updated June 2024).
