# Neuro-Adaptive UI: Cognitive Load Monitoring System

## Overview
A real-time cognitive state monitoring pipeline that utilizes EEG-based signal processing to adapt user interface density. This project demonstrates the integration of signal processing with adaptive UX design for high-focus environments.

## System Architecture
![System Diagram](ARCHITECTURE.md)
*The architecture processes raw EEG streams through PSD analysis to infer cognitive load, triggering real-time UI adaptations.*

## Visuals & Performance
### 1. EEG Signal Simulation
![EEG Signal](eeg_signal.png)
*Raw data representation from 14-channel simulated stream.*

### 2. Classifier Performance
![Performance Metrics](performance_metrics.png)
*Model accuracy assessment on synthetic cognitive load datasets.*

## Technical Stack
- **Signal Processing:** `MNE-Python`
- **Machine Learning:** `scikit-learn` (Random Forest Classifier)
- **Deployment:** Integrated via Python-based backend for real-time inference.

## How to Run
1. `source venv/bin/activate`
2. `python3 eeg_simulator.py` (To simulate stream)
3. `python3 model_trainer.py` (To train and evaluate)

---
*Developed as a research-oriented exploration of Neuro-AI pipelines.*
