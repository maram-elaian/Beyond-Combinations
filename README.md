# Beyond Combinations: Investigating Visual Generalization to Unseen Attribute–Object Combinations

## Overview

**Beyond Combinations** investigates visual compositional generalization: the ability of a model to recognize combinations of visual attributes and objects that were not observed during training.

The project uses the **CLEVR-CoGenT dataset** to study whether deep learning models can generalize beyond the shape–color associations present in their training data.

The main focus is understanding why models that achieve strong performance on familiar combinations may fail when presented with unseen combinations.

## Research Motivation

Deep learning models often learn correlations between visual attributes instead of learning representations that generalize independently across attributes.

For example, a model trained on:
- Blue cubes
- Red cylinders

may struggle to recognize a red cube or a blue cylinder, even though it has already encountered both the cube shape and the red color separately.

This project investigates the limitations of conventional classification strategies in this setting.

## Research Hypothesis

Explicit separation of structural and chromatic information at the image-processing level may improve compositional generalization beyond conventional feature factorization at the classification level.

This hypothesis motivates the investigation of alternative visual representations that distinguish object structure from color information.

## Dataset

The experiments use the **CLEVR-CoGenT dataset**, specifically its two compositional conditions:

- **Condition A:** Training combinations.
- **Condition B:** Combinations with reversed cube–cylinder color associations.

The processed dataset contains RGB object crops resized to **112 × 112 pixels**.

### Dataset Splits

| Split | Scenes | Object Crops |
|---|---:|---:|
| trainA | 70,000 | 455,024 |
| valA | 15,000 | 97,900 |
| valB_unseen | 15,000 | 64,830 |

### Shape–Color Distribution

The training split contains 16 seen shape–color classes:

- Cubes: blue, brown, gray, yellow.
- Cylinders: cyan, green, purple, red.
- Spheres: all eight colors.

The `valB_unseen` split evaluates the eight unseen cube–color and cylinder–color combinations.

## Experimental Setup

The project currently investigates two classification approaches.

### 1. Joint Classifier

The Joint Classifier predicts the combined shape–color category as a single classification target.

This approach evaluates whether a model trained on observed combinations can recognize unseen combinations without explicitly separating the attributes.

### 2. Factorized Classifier

The Factorized Classifier uses separate prediction branches for:

- Shape classification.
- Color classification.

This approach investigates whether predicting attributes independently at the classification level improves generalization to unseen combinations.

## Experimental Results

### Validation on Seen Combinations (valA)

Both approaches achieved strong performance on the familiar validation distribution.

| Metric | Joint Classifier | Factorized Classifier |
|---|---:|---:|
| Shape Accuracy | 95.72% | 95.72% |
| Color Accuracy | 95.40% | 95.40% |
| Joint Accuracy | 92.64% | 92.64% |

### Evaluation on Unseen Combinations (valB_unseen)

Both models were evaluated on 64,830 samples containing unseen shape–color combinations.

| Metric | Joint Classifier | Factorized Classifier |
|---|---:|---:|
| Shape Accuracy | 0.2715% | 1.8309% |
| Color Accuracy | 99.6329% | 95.04% |
| Joint Accuracy | Not available | 0.53% |

The Joint Classifier achieved higher color accuracy, while the Factorized Classifier showed a modest improvement in shape accuracy. However, both models exhibited extremely poor shape generalization to unseen combinations.

The Joint Classifier's joint accuracy was not computed in the saved evaluation results, so no direct comparison is reported for this metric.

### Factorized Classifier: Shortcut Analysis

An additional diagnostic analysis was conducted to investigate the Factorized Classifier's behavior on unseen combinations.

The analysis found that:

- Approximately **94.01%** of predictions followed the shape associated with the corresponding color in the training distribution.
- Shape accuracy on `valB_unseen` remained approximately **1.83%**.
- The model frequently predicted shapes consistent with the color–shape associations observed during training, rather than the actual unseen combinations.

These observations are consistent with reliance on learned color–shape correlations and suggest that independent classification heads do not necessarily eliminate shortcut behavior.

## Key Findings

The current experiments reveal several important observations:

1. Both classifiers perform well on familiar shape–color combinations.
2. Their shape recognition performance drops dramatically on unseen combinations.
3. Factorizing shape and color prediction alone does not provide reliable compositional generalization.
4. The Factorized Classifier exhibits strong color–shape shortcut behavior on unseen samples.
5. High color accuracy does not necessarily indicate successful recognition of unseen attribute–object combinations.

Together, these findings motivate further investigation into the representation of structural and chromatic information within visual models.

## Project Structure

```text
Beyond-Combinations/
│
├── configs/
│   └── config.yaml
│
├── notebooks/
│   ├── 01_data_exploration.ipynb
│   ├── 02_data_preprocessing.ipynb
│   ├── 03_joint_classifier.ipynb
│   └── 04_factorized_classifier.ipynb
│
├── src/
│   ├── dataset.py
│   ├── models.py
│   ├── train.py
│   └── evaluate.py
│
├── results/
│   ├── joint_classifier/
│   │   ├── joint_classifier_valA_results.json
│   │   ├── joint_classifier_valB_unseen_results.json
│   │   ├── stage_results.json
│   │   └── stage_results (1).csv
│   │
│   └── factorized_classifier/
│       ├── factorized_counterfactual_results.csv
│       ├── factorized_counterfactual_results.json
│       ├── factorized_detailed_metrics.csv
│       ├── factorized_detailed_metrics.json
│       ├── factorized_experiment_summary.json
│       ├── factorized_shape_by_color.csv
│       ├── factorized_shortcut_analysis.csv
│       └── factorized_shortcut_summary.json
│
├── reports/
│
├── README.md
├── requirements.txt
└── .gitignore
```

## Experimental Environment

Experiments were conducted using Kaggle with GPU acceleration.

| Component | Configuration |
|---|---|
| Python | 3.13.16 |
| PyTorch | 2.11.0+cu130 |
| Torchvision | 0.26.0+cu130 |
| NumPy | 2.1.3 |
| Pandas | 2.3.3 |
| Scikit-learn | 1.6.1 |
| GPU | 2 × Tesla T4 |
| CUDA | Available |
| Random Seed | 42 |

## Current Research Direction

The current results indicate that conventional classification-level factorization is insufficient to achieve robust generalization to unseen shape–color combinations.

The next research direction is to investigate whether explicitly separating structural and chromatic information during image processing or representation learning can reduce dependence on training-set correlations.

This direction remains under investigation and is not yet presented as a completed experimental contribution.

## Project Status

- [x] Dataset exploration.
- [x] Data preprocessing.
- [x] Joint Classifier implementation and evaluation.
- [x] Factorized Classifier implementation and evaluation.
- [x] Evaluation on seen and unseen combinations.
- [x] Detailed classification metrics.
- [x] Shape prediction diagnostics.
- [x] Color–shape shortcut analysis.
- [x] Experimental results organized in the repository.
- [ ] Investigate structural–chromatic separation.
- [ ] Design and evaluate an improved compositional generalization approach.
- [ ] Consolidate findings into a research paper.

## Author

**Maram Ashraf**  
Bachelor of Artificial Intelligence  
Al-Zaytoonah University of Jordan

GitHub: [maram-elaian](https://github.com/maram-elaian)

---

*Beyond Combinations — Investigating the limits of visual compositional generalization.*
