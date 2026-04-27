# Senolytic AI Drug Discovery

This repository explores machine learning-driven approaches for small-molecule drug discovery, with a focus on senolytic design and efficient exploration of chemical space.

The work centers on building practical pipelines that connect molecular representation, predictive modeling, and data-efficient compound prioritization.

---

## Research Motivation

The chemical space of drug-like molecules is astronomically large, making exhaustive screening infeasible. Traditional computational approaches either rely on limited virtual libraries or require expensive simulations, while biological experiments remain costly and low-throughput.

This project investigates how machine learning can be used to:

- Represent molecular structure in a form suitable for learning
- Predict molecular properties from limited data
- Generalize beyond known chemical scaffolds
- Prioritize compounds efficiently under experimental constraints

---

## Core Components

### Molecular Representation
- SMILES-based molecular encoding
- RDKit featurization
- Morgan fingerprints (ECFP)
- Transition toward graph-based representations

### Property Prediction
- QSAR (Quantitative Structure–Activity Relationship) modeling
- PyTorch-based baseline models
- Evaluation under realistic settings (e.g., scaffold split)

### Data Efficiency
- Handling noisy and imbalanced biological datasets
- Cross-validation and robust evaluation protocols
- Out-of-distribution generalization

### Active Learning
- Iterative compound selection strategies
- Uncertainty-based sampling
- Exploration vs exploitation trade-offs
- Simulation of experimental screening loops

---

## Pipeline Overview

```text
SMILES → Molecular Representation → Predictive Model → Evaluation → Active Learning → Compound Selection
