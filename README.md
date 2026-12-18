# Classification-Aware Hyperbox Merging for Complexity-Reduced Fuzzy Min-Max Neural Network (CAHM-FMNN)

## 📌 Project Overview

Fuzzy Min-Max Neural Networks (FMNN) perform classification using class-labeled hyperboxes. However, the learning process may generate a large number of hyperboxes, increasing memory usage, inference cost, and model complexity.

This project investigates **Classification-Aware Hyperbox Merging (CAHM-FMNN)**, a research-oriented strategy for reducing FMNN complexity by merging compatible same-class hyperboxes while monitoring the impact on classification behavior.

Instead of relying only on geometric closeness, the proposed method considers whether a merge preserves class discrimination on representative calibration data.

## 🎯 Research Objectives

- Reduce the number of hyperboxes in FMNN classifiers.
- Preserve predictive performance during model compression.
- Evaluate classification-aware merging against geometric-only merging and pruning.
- Analyze the trade-off between classification quality and model complexity.
- Investigate the influence of merge thresholds and classification-preservation criteria.

## 🧠 Proposed Methodology

The framework consists of the following stages:

1. **FMNN Training:** Train the initial Fuzzy Min-Max Neural Network classifier.
2. **Calibration Set Construction:** Prepare representative calibration data for evaluating candidate merges.
3. **Candidate Generation:** Identify compatible same-class hyperbox pairs.
4. **Geometric Screening:** Filter candidates based on geometric expansion and compatibility.
5. **Classification-Aware Evaluation:** Measure the effect of hypothetical merges using:
   - Prediction disagreement
   - Classification loss change
   - Class-margin degradation
6. **Merge Acceptance:** Accept merges only when the specified geometric and classification-preservation constraints are satisfied.
7. **Model Compression:** Iteratively merge eligible hyperboxes until a stopping condition is reached.
8. **Final Evaluation:** Evaluate the compressed model on an untouched test set.

## 🔬 Research Questions

- Can classification-aware merging reduce hyperbox count while retaining predictive performance?
- How does CAHM-FMNN compare with geometric-only merging and pruning?
- Which classification-preservation criterion is most effective?
- How does the approach behave on datasets with class imbalance, overlap, and varying dimensionality?

## 📊 Evaluation Metrics

### Predictive Performance
- Accuracy
- Macro-F1 Score
- Per-class Recall
- Balanced Accuracy

### Model Complexity
- Number of Hyperboxes
- Compression Ratio
- Model Storage Size
- Hyperboxes per Class

### Computational Efficiency
- Training Time
- Compression Time
- Inference Latency
- Membership Evaluations
- Peak Memory Usage

## 🧪 Experimental Design

The research methodology considers comparisons among:

- Original FMNN without compression
- Geometry-only same-class merging
- FMNN pruning
- Random eligible same-class merging
- CAHM-FMNN using prediction-disagreement cost
- CAHM-FMNN using combined classification-aware cost

Ablation studies investigate the contribution of individual merge criteria, calibration-set size, geometric screening, and candidate-generation strategies.

## 💻 Technologies

- Python
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- Jupyter Notebook
- Google Colab

## 📂 Project Files

- `FMNN_CAHM_Group6.ipynb` — Implementation and experimental notebook
- `README.md` — Project overview and documentation

## ▶️ Running the Project

1. Download or clone this repository.
2. Open the `.ipynb` notebook using Google Colab or Jupyter Notebook.
3. Install the required Python libraries.
4. Execute the notebook cells in sequence.

## 🚀 Potential Research Contributions

The research investigates:

- A classification-aware FMNN compression strategy.
- Merge selection based on decision-preservation signals.
- A constrained greedy hyperbox merging approach.
- Empirical analysis of accuracy, complexity, and inference efficiency.

The proposed contributions and novelty require experimental validation and systematic literature review.

## 👩‍💻 Author

**Nausheen Kausar**

B.Tech – Computer Science and Engineering
