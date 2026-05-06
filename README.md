# Stackelberg Federated Learning with GAN-Based Optimization

## Overview

This project presents a simulation framework for optimizing federated learning using a Stackelberg game model combined with GAN-inspired data smoothing.

Federated learning systems face two major challenges:

* Non-IID (non-identically distributed) data across clients
* Lack of effective incentive mechanisms for client participation

This work addresses both by integrating game-theoretic optimization with data quality improvement techniques.

---

## Key Contributions

* Stackelberg game-based incentive mechanism for federated learning
* Simulation of non-IID data using Dirichlet distribution
* GAN-inspired data smoothing to improve class balance
* Multi-task cost optimization for workers
* Comparative analysis between baseline and proposed approaches
* Visualization of system performance through a multi-metric dashboard

---

## Methodology

### Data Distribution

The dataset is partitioned across workers using a Dirichlet distribution to simulate realistic non-IID conditions.

### Data Quality Measurement

Data quality is quantified using Shannon entropy to measure class balance across workers.

### Data Smoothing

A GAN-inspired approach is used to iteratively balance class distributions by augmenting minority classes.

### Stackelberg Game Model

* Requesters act as leaders and determine payment strategies
* Workers act as followers and decide effort levels based on incentives

Worker utility:
Profit = Payment − Cost of effort

Requester utility:
Profit = Value of model accuracy − Total payments

### Optimization Process

The system iteratively updates payments and effort levels until convergence toward equilibrium.

---

## Results

The proposed approach demonstrates:

* Improved system utility
* Higher average model accuracy
* Increased worker utility
* Better convergence stability

A comprehensive dashboard is generated to visualize these metrics, including utility trends, accuracy, payment allocation, and data quality improvements.

---

## Conclusion

This project shows that combining game theory with data optimization techniques can significantly improve federated learning performance in non-IID environments.
