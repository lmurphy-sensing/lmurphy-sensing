# Adaptive Digital Beamforming Using Deep Reinforcement Learning

## Overview

This repository investigates the application of Deep Reinforcement
Learning (DRL) and neural weight mutation to Adaptive Digital
Beamforming (ADBF) in simulated phased array systems.

The project explores how reinforcement learning agents can adapt
beamforming configurations in dynamic environments containing
moving signal sources, directional interference, and receiver noise.

This research extends an academic reinforcement learning project
and is currently under development.

## Research Objectives

- Model a uniform linear antenna array using complex steering vectors.
- Develop a reinforcement learning environment for adaptive beamforming.
- Implement Double Deep Q-Learning (DDQN).
- Investigate neural weight mutation as a policy optimization technique.
- Evaluate interference mitigation and signal reception performance.
- Compare learning-based approaches with conventional beamforming methods.

## Methodology

The simulation models an eight-element uniform linear array (ULA)
with half-wavelength antenna spacing.

The reinforcement learning agent observes estimated signal
directions, interference conditions, and candidate beam responses
to select discrete beam steering adjustments.

The reward function is derived from the
Signal-to-Interference-plus-Noise Ratio (SINR).

The study also investigates Gaussian perturbations to trained
neural network parameters to evaluate whether mutation and
candidate selection can improve policy performance.

## Algorithms

- Double Deep Q-Network (DDQN)
- Epsilon-Greedy Exploration
- Experience Replay
- Target Networks
- Gaussian Neural Weight Mutation
- Minimum Variance Distortionless Response (MVDR)
- Conventional Direction Tracking

## Performance Metrics

- Signal-to-Noise Ratio (SNR)
- Signal-to-Interference-plus-Noise Ratio (SINR)
- Interference-to-Noise Ratio Reduction
- Average Reward
- Training Progress
- Policy Generalization

## Repository Structure

```text
Adaptive-Digital-Beamforming-RL/
├── notebooks/
│   ├── radar.ipynb
│   └── study.ipynb
├── src/
│   ├── radar.py
│   └── study.py
├── results/
├── figures/
├── requirements.txt
└── README.md
```

## Notebooks

### radar.ipynb

Establishes the baseline phased array environment and implements
Double DQN for adaptive beam steering.



### study.ipynb

Extends the baseline simulation to investigate neural weight
mutation and policy selection across multiple training seeds.

## Installation

To clone the repository:

```bash
git clone https://github.com/YOUR_USERNAME/Adaptive-Digital-Beamforming-RL.git
cd Adaptive-Digital-Beamforming-RL
```

Install dependencies.

```bash
pip install -r requirements.txt
```

Launch Jupyter Notebook.

```bash
jupyter notebook
```

Alternatively, upload either notebook to Google Colab.

## Simulation Parameters

| Parameter | Value |
|-----------|-------|
| Antenna Elements | 8 |
| Array Geometry | Uniform Linear Array |
| Element Spacing | Half Wavelength |
| Input SNR | 0 dB |
| Input INR | 20 dB |
| Steps per Episode | 64 |
| Learning Rate | 0.001 |
| Discount Factor | 0.90 |
| Batch Size | 64 |
| Replay Buffer | 20,000 |
| Mutation Standard Deviation | 0.01 |



## Assumptions

The current simulation uses analytical narrowband signal powers,
estimated source directions, and a constrained beam steering
codebook.

The implementation has not been validated against physical
radar hardware.

## Future Work

- Continuous beamforming weight optimization
- Multiple interference sources
- Mutation during reinforcement learning training
- Array scalability analysis
- Computational complexity analysis
- Hardware implementation and validation
