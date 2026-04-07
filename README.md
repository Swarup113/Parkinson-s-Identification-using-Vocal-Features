# Parkinson's Disease Early Detection using Vocal Features

---

## Overview
Parkinson’s Disease (PD) is a progressive neurodegenerative disorder that impairs motor functions. Early detection is critical, and vocal features often reveal symptoms before physical impairments become noticeable. This repository presents a hybrid ML/DL framework for PD detection using multisource vocal datasets, feature selection, data augmentation, and explainable AI for interpretable diagnostics.

The proposed Attention-based LSTM-BiGRU model achieved superior performance across multiple datasets and validation strategies.

---

## Research Objectives

| Objective ID | Description |
|--------------|------------|
| O1 | Early detection of PD using vocal features |
| O2 | Evaluate ML, DL, and hybrid models with attention mechanisms |
| O3 | Apply data augmentation and feature selection for improved generalization |
| O4 | Interpret model predictions using Explainable AI |

---

## Datasets

| Dataset | Description | Notes |
|--------|------------|------|
| Speech Recordings | Audio recordings of patient speech | Primary source for analysis |
| Biomedical Voice Metrics | Acoustic features extracted from speech | Structured numeric data |
| Replicated Voice Recordings | Repeated recordings for consistency | Used for validation |

---

## Data Processing Techniques

| Technique | Purpose |
|----------|--------|
| Preprocessing | Cleaning and normalization of speech and numeric data |
| Feature Selection | Boruta method for optimal feature reduction |
| Data Augmentation | Grouped SMOTE and Conditional GAN (cGAN) with structured conditioning |
| Data Splitting | Training, validation, and test sets |

---

## Model Architecture Comparison

| Category | Model | Description |
|----------|------|------------|
| DL | Attention-based LSTM | Captures sequential dependencies with attention |
| DL | BiGRU | Learns bidirectional temporal patterns |
| Hybrid | LSTM-BiGRU with Attention | Combines sequential learning and attention for improved performance |
| ML | Traditional Classifiers | Baseline performance comparison |
| Ensemble | Hybrid/Ensemble Models | Aggregated predictions for stability |

---

## Methodology Pipeline

| Step | Process | Description |
|------|--------|------------|
| 1 | Data Acquisition | Multisource speech datasets |
| 2 | Preprocessing | Noise removal, normalization, feature extraction |
| 3 | Feature Selection | Boruta for top features |
| 4 | Data Augmentation | SMOTE and cGAN for class balance and data increase |
| 5 | Model Training | ML, DL, hybrid, and ensemble models |
| 6 | Hyperparameter Tuning | Optimizer and parameter optimization |
| 7 | Validation | K-fold and LOPO cross-validation |
| 8 | Explainability | Explainable Boosting Machines (EBM) analysis |

---

## Evaluation Metrics

| Metric | Purpose |
|--------|--------|
| Accuracy | Overall prediction correctness |
| F1 Score | Balance between precision and recall |
| ROC Curve | Classification performance across thresholds |
| Confusion Matrix | True vs predicted distribution |
| Loss Curve | Training convergence monitoring |

---

## Validation Techniques

| Technique | Description |
|----------|------------|
| K-Fold Cross-Validation | Multi-fold robustness evaluation |
| LOPO Cross-Validation | Leave-One-Participant-Out for generalizability |
| Hyperparameter Tuning | Optimize model parameters for best performance |

---

## Results

| Model | Dataset | Accuracy |
|-------|--------|---------|
| Attention-based LSTM-BiGRU | Speech Recordings | 97.50% |
| Attention-based LSTM-BiGRU | Biomedical Voice Metrics | 96.92% |
| Attention-based LSTM-BiGRU | Replicated Voice Recordings | 96.25% |

---

## Model Performance Summary

| Aspect | Observation |
|--------|------------|
| Best Model | Attention-based LSTM-BiGRU |
| Performance | High accuracy across datasets |
| Generalization | Validated through K-fold and LOPO CV |
| Stability | Consistent across validation strategies |

---

## Explainability Analysis

| Method | Purpose |
|--------|--------|
| EBM | Interpret contribution of key vocal features to model predictions |

---

## Key Contributions

- Hybrid Attention-based LSTM-BiGRU model for PD detection  
- Multisource vocal dataset utilization and augmentation (SMOTE, cGAN)  
- Feature selection using Boruta  
- Explainable AI with EBM for interpretability  
- Validation via K-fold and LOPO cross-validation  

---

## Project Structure

| Directory/File | Description |
|---------------|------------|
| data/ | Raw and augmented vocal datasets |
| preprocessing/ | Scripts for cleaning, feature extraction, and augmentation |
| models/ | Model architectures and saved weights |
| experiments/ | Training and evaluation scripts |
| results/ | Performance metrics, plots, and analysis |
| explainability/ | EBM analysis scripts |
| README.md | Project documentation |

---

## Ethical Considerations

| Concern | Description |
|--------|------------|
| Data Privacy | Patient voice data confidentiality |
| Bias | Model performance may vary across demographics |
| Clinical Use | Research only; not a substitute for professional diagnosis |

## DOI
https://doi.org/10.1109/ICCIT64611.2024.11021796

---

## Disclaimer
This project is intended strictly for research and academic purposes. It is not a substitute for professional medical diagnosis or treatment.

---

## Keywords

| Domain | Terms |
|-------|------|
| Application | Parkinson's Disease Detection, Early Diagnosis, Vocal Features |
| Techniques | Deep Learning, Hybrid Models, Attention Mechanisms |
| Methods | Data Augmentation (SMOTE, cGAN), Feature Selection (Boruta) |
| Explainability | EBM, Interpretability |

## Citation
@INPROCEEDINGS{11021796,
  author={Muntaha, Sidratul and Dewanjee, Swarup and Uddin, Mohammed Nazim},
  booktitle={2024 27th International Conference on Computer and Information Technology (ICCIT)}, 
  title={Vocal Features-Driven Parkinson’s Identification through Attention-Based LSTM-BiGRU with LOPO CV and EBM}, 
  year={2024},
  volume={},
  number={},
  pages={1305-1310},
  keywords={Adaptation models;Accuracy;Attention mechanisms;Decision making;Computer architecture;Feature extraction;Recording;Usability;Long short term memory;Diseases;Parkinson’s Disease;Speech and Vocal Features;LOPO CV;Boruta;Attention LSTM-BiGRU;EBM},
  doi={10.1109/ICCIT64611.2024.11021796}}
