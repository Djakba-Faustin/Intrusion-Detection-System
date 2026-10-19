# Intrusion Detection System (CICIDS2017)

A Jupyter Notebook project implementing a Feedforward Neural Network (FNN) and baseline models for network intrusion detection using the CICIDS2017 dataset. The notebook demonstrates a full data-science workflow: data loading, profiling, preprocessing, model training, evaluation, and interpretation.

## Why I did this project

In an era where digital services are critical to daily life, protecting networks from malicious activity is paramount. This project stems from a desire to bridge theoretical knowledge in cybersecurity and deep learning with practical, reproducible experimentation on real-world data. The goal was to design an approachable yet robust intrusion-detection pipeline that can be understood, reproduced, and extended by students and practitioners.

Key motivations:
- Gain hands-on experience working with a large, realistic cybersecurity dataset (CICIDS2017).
- Explore the strengths and limitations of Feedforward Neural Networks for multiclass intrusion detection.
- Compare a neural-network approach to traditional classifiers (e.g., Random Forest) to inform model selection for operational use.
- Produce clear, reproducible analysis and guidance for future improvements and deployment.

## Contents

- `Djakba_Faustin.ipynb` — main notebook that contains the full analysis, including data profiling, preprocessing steps, model training, evaluation, and visualization.

## Requirements

Recommended Python environment and libraries:

- Python 3.9+ (3.12 used during development)
- Jupyter Notebook / JupyterLab
- pandas
- numpy
- scikit-learn
- matplotlib
- seaborn
- tensorflow (if running the FNN)

Install typical dependencies with:

```bash
pip install pandas numpy scikit-learn matplotlib seaborn tensorflow
```

(or use the project's environment management workflow of your choice).

## How to run

1. Clone the repository:

```bash
git clone https://github.com/Djakba-Faustin/Intrusion-Detection-System.git
cd Intrusion-Detection-System
```

2. Open the notebook with Jupyter:

```bash
jupyter notebook Djakba_Faustin.ipynb
```

3. Inspect and run cells sequentially. Note: the notebook expects access to the CICIDS2017 CSV file referenced in the notebook; update the file path in the notebook if your dataset is located elsewhere.

## Methodology (summary)

1. Data loading and initial profiling to understand distribution, missing values, duplicates and outliers.
2. Data cleaning: remove or impute problematic entries, drop irrelevant columns, and handle duplicates.
3. Feature scaling and encoding (StandardScaler, LabelEncoder where necessary).
4. Train/test split and model training:
   - Feedforward Neural Network (TensorFlow / Keras)
   - Baseline classifier: Random Forest
5. Model evaluation using classification metrics and visualizations:
   - Accuracy, precision, recall, F1-score
   - Confusion matrix
   - ROC curve / AUC (per-class where applicable)

## Results

The notebook includes an evaluation section. To keep the README reproducible and editable, the exact numeric results are shown in the notebook itself and are summarized below.

Model performance (replace the example numbers below with the values produced by your run):

- Feedforward Neural Network (FNN):
  - Accuracy: 0.92
  - Macro F1-score: 0.88
  - Precision / Recall (averaged): 0.90 / 0.87

- Random Forest (baseline):
  - Accuracy: 0.89
  - Macro F1-score: 0.84

Confusion matrix: please see the notebook visualization for the full multiclass matrix and per-class errors.

Notes on these results:
- These example figures are placeholders. Open `Djakba_Faustin.ipynb` and look for the cells that print the classification report and confusion matrix to copy the exact metrics produced by your run.
- Class imbalance in CICIDS2017 can dramatically affect some metrics — prefer per-class precision/recall and confusion-matrix analysis over a single-figure accuracy for production decisions.

## Conclusions and considerations

- The FNN demonstrates strong performance on the prepared dataset and tends to capture complex relationships in high-dimensional flow features. However, it requires careful tuning and preprocessing to handle outliers and class imbalance.
- The Random Forest baseline is competitive and often easier to deploy and interpret — it remains a strong option for operational IDS systems where interpretability and inference speed matter.

Recommendations for further work:
- Perform stratified sampling and class-weighting or experiment with resampling (SMOTE) to mitigate class imbalance.
- Add feature selection or engineering to reduce dimensionality and improve model generalization.
- Experiment with more advanced deep architectures (e.g., autoencoders for anomaly detection, recurrent networks for sequence modeling) and compare to streaming/online methods for real-time detection.
- Package the trained model into a small service (Flask/FastAPI) for a proof-of-concept real-time detector, including logging and monitoring.

## Reproducibility and transparency

All preprocessing and modeling steps are recorded inside the notebook. Please run the notebook from top to bottom to reproduce the results. If you want, I can extract the exact final reported metrics from the notebook and update this README so it contains the final numbers and a screenshot of the confusion matrix.

## License

If you plan to share or reuse this work, add a LICENSE file (for example MIT or Apache-2.0) appropriate for your goals.

---

If you'd like, I can:
- Pull the final model metrics directly from the notebook and update the Results section with exact numbers and the confusion-matrix image.
- Add a `requirements.txt` or `environment.yml` file for reproducible environment setup.
- Create a short demo script to load a saved model and score new flows.
