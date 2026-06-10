# Fiddle Tour: Fraudulent Taxi Trip Detection using KNN

<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white"/>
  <img src="https://img.shields.io/badge/Scikit--learn-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white"/>
  <img src="https://img.shields.io/badge/Published-IJDRD%202024-brightgreen?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/Conference-ICADSIS%202022-blue?style=for-the-badge"/>
</p>

> **Mini Project** · National Engineering College, India · Feb 2022
> Published in IJDRD Jan 2024 · Presented at ICADSIS May 2022

---

## Project Overview

The global taxi industry loses significant revenue and passenger trust to unmetered trips, where drivers bypass the fare meter and charge arbitrary amounts. Existing map-matching detection approaches struggled with the non-linear, high-dimensional nature of GPS trajectory data.

This project introduces **Fiddle Tour**, a KNN-based fraud detection system for unmetered taxi trips. It replaces the map-matching baseline with a K-Nearest Neighbour classifier trained on engineered trajectory features, achieving improved classification accuracy. This work was later published and formed the foundational study for the larger [AdaBoost and XGBoost thesis project](https://github.com/ramyasp64/fiddle-tour-adaboost-xgboost).

---

## Problem Statement

- GPS data in urban environments is noisy and sparse
- Fraudulent routes are deliberately constructed to look legitimate
- Rule-based map-matching systems produce high false-negative rates
- Taxi drivers negotiating unmetered fares is difficult to detect from trip data alone

---

## Methodology

```
GPS Trip Data
    → Data Preprocessing (NLTK tokenisation, stemming, Bag-of-Words)
    → Feature Engineering (trajectory, distance, fare, route features)
    → KNN Classification (k optimised via cross-validation)
    → Model Serialisation (Pickle)
    → GUI Prediction (Tkinter)
    → Output: Fraud / Legitimate label
```

**Dataset:** NYC taxi trip data (2,999 records, 8 features including GPS pickup/dropoff coordinates, passenger count, fare amount, and binary fraud label). 75% training / 25% testing split.

---

## Publication and Recognition

| | |
|--|--|
| **Publication** | "Fiddle Tour: Detection of Fraudulent Taxi Trips using KNN" |
| **Journal** | International Journal of Novel Research and Development (IJDRD) |
| **Published** | January 2024 |
| **Conference** | ICADSIS: International Virtual Conference on Advances in Digital Transformation, Software Technologies and Intelligent IoT Systems |
| **Presented** | May 2022 |

---

## Repository Contents

| File | Description |
|------|-------------|
| `training.py` | Model training: preprocessing, KNN fitting, Pickle serialisation |
| `test.py` / `test1.py` | Testing and prediction scripts |
| `taxi.json` | Trip data used for training and testing |
| `taxi_dataset_2.csv` | Dataset (2,999 records) |
| `knnpickle_file` / `taxi.pickle` | Serialised trained models |
| `Fiddle Tour PPT - Final.pptx` | Full project presentation slides |
| `FIDDLE TOUR Report.pdf` | Complete project report (PDF) |
| `Final Project Report.docx` | Complete project report (Word document) |
| `Miniproject Paper.docx` | The published research paper (Word document) |

---

## Tech Stack

`Python` `Scikit-learn` `KNN` `NLTK` `NumPy` `Pandas` `Pickle` `Tkinter`

---

## Related Work

This is the foundational study for the B.Tech thesis project:
[Fiddle Tour: AdaBoost and XGBoost](https://github.com/ramyasp64/fiddle-tour-adaboost-xgboost), which extends the approach with ensemble learning and a novel heuristic trajectory construction algorithm for sparse GPS data.

---

## Author

**Ramya Subramanian Porselva Bharathi**
B.Tech Information Technology · National Engineering College, India
First-Class Distinction · CGPA 8.65/10
[LinkedIn](https://www.linkedin.com/in/ramya_sp) · [GitHub](https://github.com/ramyasp64)
