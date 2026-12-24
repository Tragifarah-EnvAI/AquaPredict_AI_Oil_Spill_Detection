🌊 AquaPredict AI: Satellite SAR Marine Oil Spill Detection

An end-to-end Machine Learning and Explainable AI (XAI) pipeline designed to detect marine oil spills and distinguish them from natural look-alike phenomena (such as biogenic slicks or harmful algal blooms) using Synthetic Aperture Radar (SAR) satellite measurements.
Developed as a research portfolio project for AI for Science applications.

🔬 1. Environmental Problem & Scientific Challenge

Monitoring marine oil pollution via satellite SAR imagery faces two critical challenges:
1. Look-Alike Phenomena: Natural oceanic features (algal blooms, calm sea surfaces) mimic the dark radar signatures of oil slicks, causing high false-alarm rates.
2. Severe Class Imbalance: Actual oil spills are rare events compared to normal sea surfaces (only 4.4% of detected patches in this dataset), causing standard ML models to miss real environmental hazards.
3. ![Class Distribution](1_class_distribution%20(1).png)

⚙️ 2. Methodology & Rigorous Validation

Using the benchmark UCI / OpenML Satellite SAR Oil Spill Dataset (Kubat et al., 937 satellite slick patches across 49 anonymized radar/geometric features):
• Stratified 70/15/15 Split: Partitioned data into 70% training, 15% validation (strictly for threshold selection), and 15% unseen test set (135 normal vs. 6 oil spill patches) to prevent data leakage.
• Imbalance Handling (SMOTE): Applied Synthetic Minority Over-sampling Technique exclusively to the training split.
• Classification & Explainability: Trained a Random Forest Classifier to capture non-linear physical relationships and extract feature importances.

📊 3. Unseen Test Set Results & Validation Thresholding

By optimizing the decision threshold strictly on the validation set (0.35), the model achieved substantial sensitivity gains on the unseen test set compared to the default baseline:
• Unseen Test Recall (Oil Spill): 0.50 (detecting 50% of rare spill events vs. near-zero baseline detection).
• Unseen Test Precision (Oil Spill): 0.43 | F1-Score: 0.46 | Overall Accuracy: 95%.
![Threshold Optimization](3_threshold_optimization%20(1).png)

🧠 4. Explainable AI (XAI): Feature Importance

Extracting feature importances identified attr47 as the most influential radar/geometric feature distinguishing anthropogenic oil spills from natural look-alikes.
![Feature Importance](2_feature_importance%20(1).png)

🚀 5. Future Directions

• Extending this SAR look-alike discrimination pipeline to multi-spectral/hyperspectral missions (PACE, EMIT, Sentinel-2) for harmful algal bloom (HAB) and coastal water-quality forecasting.
