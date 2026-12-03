# Early Detection of Parkinson's Disease from Speech Signals

This repository contains Jupyter notebooks, presentation slides, supporting documentation, and reference papers for the academic seminar **"Automatic Detection of Parkinson's Disease in Early Stages"** (Supervised by Dr. Mohammad Mansouri, prepared by Zhivar Karimi).

## Repository Structure

* `README.md` — Project overview, methodology, experimental results, and setup instructions.
* `requirements.txt` — Python dependencies for running the notebooks.
* `.gitignore` — Excludes virtual environments, cache files, and raw dataset files.
* `notebooks/`
  * `Seminar_2.ipynb` — Custom `m-arcsinh` kernel SVM implementation.
  * `Seminar_P_8.ipynb` — Comparative study of KNN, MLP, SVM, and RF with feature selection.
* `docs/`
  * `Seminar.pdf`
  * `Seminar.pptx`
  * `Automatic-Detection-of-Parkinsons-Disease-in-Early-Stages.pptx`
  * `توضیحات_1.docx`
  * `توضیحات اسلاید.docx`
  * `توضیحات اسلاید.pdf`
* `references/`
  * `m-ark-Support Vector Machine for Early Detection of Parkinson’s Disease from Speech Signals.pdf`
  * `Automatic Parkinson disease detection at early stages as a pre-diagnosis tool by using classifiers and a small set of vocal features.en.fa.pdf`

## Methodology

Speech impairments (hypokinetic dysarthria) appear in up to 90% of Parkinson's Disease (PD) patients during early stages, making vocal biomarkers a non-invasive and cost-effective screening tool. This repository implements two complementary machine learning pipelines:

### 1. Custom Hyperbolic Kernel SVM (`notebooks/Seminar_2.ipynb`)
* **Dataset & Preprocessing:** Evaluates speech features from the UCI Parkinson's datasets (`pd_speech_features_1.csv` and `parkinsons.data`), applying independent `MinMaxScaler` normalization to map acoustic attributes into a bounded range prior to kernel computation.
* **Custom Kernel Design:** Implements the modified inverse hyperbolic sine (`m-arcsinh`) kernel function and integrates it directly into `scikit-learn`'s Support Vector Classifier (`SVC`).
* **Evaluation Protocol:** Validates classification reliability using 5-fold cross-validation alongside detailed precision, recall, F1-score, and accuracy reports.

### 2. Feature Selection & Multi-Classifier Benchmark (`notebooks/Seminar_P_8.ipynb`)
* **Dataset & Preprocessing:** Uses the UCI Parkinson's Disease Classification dataset (`pd_speech_features_1.csv`, comprising 754 vocal features across 252 subjects: 188 PD patients and 64 healthy controls). Features are standardized via `StandardScaler` and partitioned using an 80/20 train-test split.
* **Dimensionality Reduction & Feature Selection:**
  * Applies univariate filter selection (`SelectKBest` with ANOVA F-value, $k=10$) to isolate the top 10 most discriminative acoustic features for **MLP** and **SVM**.
  * Applies Recursive Feature Elimination with Cross-Validation (`RFECV` with 5-fold `StratifiedKFold`) for **Random Forest**, automatically selecting an optimal subset of 87 features.
* **Model Architectures & Hyperparameters:**
  * **K-Nearest Neighbors (KNN):** $k=3$ on the full standardized feature set (754 features).
  * **Random Forest (RF):** 100 decision trees (`n_estimators=100`, `max_depth=150`) trained on the 87 `RFECV`-selected features.
  * **Support Vector Machine (SVM):** Radial Basis Function (RBF) kernel ($C=10$, $\gamma=0.01$) trained on the top 10 `SelectKBest` features.
  * **Multi-Layer Perceptron (MLP):** Neural network with a single hidden layer of 7 neurons trained on the top 10 `SelectKBest` features.
* **Evaluation Metrics:** Compares classifiers across **Accuracy, Recall (Sensitivity), Precision, F1-Score, Matthews Correlation Coefficient (MCC), ROC-AUC, and Specificity**.

## Experimental Results Summary

Results obtained on the UCI Parkinson's Disease Classification dataset (`pd_speech_features_1.csv`) in `Seminar_P_8.ipynb`:

| Classifier | Feature Selection | Features Used | Accuracy | Recall | Precision | F1-Score | MCC | ROC-AUC | Specificity |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **KNN ($k=3$)** | None (All Scaled) | 754 | **0.92** | 0.98 | **0.92** | **0.95** | **0.78** | **0.86** | **0.74** |
| **Random Forest** | `RFECV` (5-fold) | 87 | 0.88 | 0.96 | 0.88 | 0.92 | 0.65 | 0.79 | 0.61 |
| **SVM (RBF)** | `SelectKBest` ($k=10$) | 10 | 0.84 | **0.99** | 0.83 | 0.90 | 0.54 | 0.69 | 0.39 |
| **MLP** | `SelectKBest` ($k=10$) | 10 | 0.83 | 0.94 | 0.85 | 0.89 | 0.50 | 0.72 | 0.50 |

> **Literature Comparison:** In the reference study by Solana-Lavalle et al. (2020), wrapper-based feature subset selection (8–20 features) with 10-fold cross-validation achieved its highest performance with **SVM-RBF** (`Accuracy = 94.7%`, `F1 = 0.9633`). In the local notebook implementation (`Seminar_P_8.ipynb`), an 80/20 train-test split with `SelectKBest`/`RFECV` achieved the highest overall accuracy (`92%`) and F1-score (`0.95`) with **KNN**, while **SVM** achieved the highest sensitivity (`99%` recall).

## Dataset Setup

Raw dataset files are excluded from version control via `.gitignore`. To run the notebooks locally:
1. Download the Parkinson's Disease datasets from the [UCI Machine Learning Repository](https://archive.ics.uci.edu/):
   * *Parkinson's Disease Classification Dataset* (`pd_speech_features_1.csv`)
   * *Oxford Parkinson's Disease Detection Dataset* (`parkinsons.data`)
2. Place them in a local `data/` directory (e.g., `data/pd_speech_features_1.csv`) and update the dataset path variable in the notebooks if needed.

## Getting Started

1. Clone the repository:
   `git clone https://github.com/zhikarimi/parkinsons-speech-classification-seminar.git`
   `cd parkinsons-speech-classification-seminar`

2. Create and activate a virtual environment (Python 3.12):
   `py -3.12 -m venv .venv`
   `.\.venv\Scripts\Activate.ps1`

3. Install dependencies:
   `pip install -r requirements.txt`

4. Launch Jupyter Notebook:
   `jupyter notebook`

## References

1. Parisi, L., Zaernia, A., Ma, R., & Youseffi, M. (2021). *m-ark-Support Vector Machine for Early Detection of Parkinson's Disease from Speech Signals*. International Journal of Mathematics and Computers in Simulation, 15, 34–41. DOI: `10.46300/9102.2021.15.7`
2. Solana-Lavalle, G., Galán-Hernández, J. C., & Rosas-Romero, R. (2020). *Automatic Parkinson disease detection at early stages as a pre-diagnosis tool by using classifiers and a small set of vocal features*. Biocybernetics and Biomedical Engineering, 40(1), 505–516. DOI: `10.1016/j.bbe.2020.01.003`