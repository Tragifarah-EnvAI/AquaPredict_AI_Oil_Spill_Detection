# 🌊 AquaPredict AI: Satellite-Based Marine Oil Spill Detection

An end-to-end Machine Learning and Explainable AI (XAI) pipeline designed to detect marine oil spills and distinguish them from natural look-alike phenomena (such as biogenic slicks or low-wind zones) using Synthetic Aperture Radar (SAR) satellite measurements.

*Developed as a research portfolio project for AI for Science applications.*

---

## 🔬 1. Environmental Problem & Scientific Challenge
Monitoring marine oil pollution via satellite SAR imagery faces two critical challenges:
1. **Look-Alike Phenomena:** Natural oceanic features (algal blooms, calm sea surfaces) mimic the dark radar signatures of oil slicks, causing high false-alarm rates.
2. **Severe Class Imbalance:** Actual oil spills are rare events compared to normal sea surfaces (only **4.4%** of detected patches in this dataset), causing standard ML models to miss real environmental hazards.

![Class Distribution](1_class_distribution.png)

---

## ⚙️ 2. Methodology & Pipeline
Using the benchmark **UCI / OpenML Satellite Oil Spill Dataset** (937 satellite patches across 49 physical and spectral features):
* **Stratified Train-Test Split (80/20):** Preserving the real-world rarity of oil spills in the unseen test set (180 normal vs. 8 oil spill cases).
* **Imbalance Handling (SMOTE):** Applied Synthetic Minority Over-sampling Technique strictly on training data to prevent data leakage while enabling the model to learn oil spill signatures.
* **Classification & Explainability:** Trained a **Random Forest Classifier** to capture non-linear physical relationships and extract feature importances.
* **Cost-Sensitive Threshold Tuning:** Optimized the decision threshold to maximize disaster detection (**Recall**) while maintaining operational alert accuracy (**Precision**).

---

## 📊 3. Key Results & Optimization

| Model Stage | Decision Threshold | Precision (Oil Spill) | Recall (Oil Spill) | F1-Score |
| :--- | :---: | :---: | :---: | :---: |
| **1. Baseline Random Forest** | 0.50 | 0.50 | 0.12 | 0.20 |
| **2. SMOTE-Enhanced Model** | 0.50 | 0.67 | 0.50 | 0.57 |
| **3. Threshold-Optimized (Final)** | **0.35** | **0.625** | **0.625** | **0.625** |

### Precision-Recall Trade-off for Early Warning
By analyzing the Precision-Recall curve across thresholds, **0.35** was identified as the optimal operational threshold—achieving a **5x improvement in Recall** over the baseline model without sacrificing alert reliability.

![Threshold Optimization](3_threshold_optimization.png)

---

## 🧠 4. Explainable AI (XAI): Physical Insights
Extracting feature importances revealed that **`attr47`** (representing spectral contrast/intensity ratios between the slick and surrounding water) is the primary physical driver distinguishing oil spills from natural look-alikes.

![Feature Importance](2_feature_importance.png)

---

## 🚀 5. Future Directions
* Integrating multi-spectral optical bands (Sentinel-2) with SAR data to classify multiple marine pollutants (oil, algal blooms, and marine plastics).
* Deploying the trained model as an automated near-real-time early warning API.
