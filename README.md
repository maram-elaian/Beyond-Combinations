# Beyond Combinations
### Investigating Visual Generalization to Unseen Attribute–Object Combinations

## Overview

Beyond Combinations is a Deep Learning research project investigating visual compositional generalization: the ability of a model to recognize combinations of visual attributes that were not observed together during training.

Using the CLEVR-CoGenT dataset, the project examines how Convolutional Neural Networks (CNNs) learn and represent object attributes, with a particular focus on shape and color.

The project compares conventional joint classification with factorized multi-task classification and investigates whether explicitly separating structural and chromatic visual information can improve generalization to unseen shape–color combinations.

For example, a model may observe red cubes, blue cubes, and blue cylinders during training, then be evaluated on a red cylinder—a combination it has never encountered.

## Research Objectives

- Investigate the generalization limitations of conventional visual classification models.
- Compare joint classification with factorized multi-task classification.
- Explore separate representations of structural and chromatic visual information.
- Investigate feature fusion strategies for combining structural and color representations.
- Evaluate whether disentangling visual characteristics improves recognition of unseen attribute combinations.
- Analyze model behavior, classification errors, and shortcut learning across seen and unseen combinations.

## Dataset

**CLEVR-CoGenT (Compositional Generalization Test)**

CLEVR-CoGenT is a synthetic visual dataset designed to evaluate compositional generalization under controlled changes in object attributes.

The project uses object-level image crops and their corresponding metadata, derived from CLEVR-CoGenT.

The experimental setup includes:

- **Condition A:** Training and validation samples containing the shape–color combinations observed during training.
- **Condition B:** Evaluation samples containing selected unseen shape–color combinations.

The dataset includes:
- Three object shapes: Cube, Cylinder, and Sphere.
- Eight object colors.
- Object-level image crops with corresponding metadata and scene annotations.

The processed dataset is organized into the following splits:

| Split | Scenes | Object Crops |
|---|---:|---:|
| trainA | 70,000 | 455,024 |
| valA | 15,000 | 97,900 |
| valB_unseen | 15,000 | 64,830 |

The training condition contains 16 observed shape–color classes. The unseen validation condition contains eight previously unseen cube–color and cylinder–color combinations.

Dataset source: [CLEVR – Stanford University](https://cs.stanford.edu/people/jcjohns/clevr/)

## Research Approach

### Model A – Joint Classifier

A CNN that predicts each shape–color combination as a separate class.

The model serves as a baseline for evaluating conventional classification under compositional distribution shifts.

**Validation result:**

- valA Joint Accuracy: **99.55%**

The Joint Classifier's evaluation on valB_unseen has not yet been included in the reported results.

### Model B – Factorized Multi-Head Classifier

A CNN-based multi-task architecture with separate prediction heads:

- **Shape Head:** Predicts one of three object shapes.
- **Color Head:** Predicts one of eight object colors.

The architecture aims to learn shape and color as separate prediction tasks rather than treating every shape–color combination as an independent class.

**Evaluation Results**

| Metric | valA | valB_unseen |
|---|---:|---:|
| Shape Accuracy | 95.72% | 1.83% |
| Color Accuracy | 95.40% | 95.04% |
| Joint Accuracy | 92.64% | 0.53% |

The results show that strong color recognition and good performance on seen combinations do not necessarily translate into successful compositional generalization.

Despite its factorized prediction heads, the model exhibits a substantial failure in recognizing unseen shapes.

### Shortcut Learning Analysis

An additional diagnostic experiment investigated whether the Factorized Classifier relies on shape–color associations learned from the training distribution.

On valB_unseen, **94.01% of shape predictions followed the shape associated with the corresponding color in trainA**.

This behavior indicates a strong reliance on learned color–shape correlations rather than reliable shape recognition for unseen combinations.

The findings highlight an important limitation: separating prediction heads alone does not guarantee disentangled visual representations or compositional generalization.

### Model C – Structural and Chromatic Representation

An exploratory research direction investigating the separation of two complementary types of visual information:

- **Structural Representation:** Captures object geometry, shape, contours, and spatial structure.
- **Chromatic Representation:** Captures color-related information and appearance characteristics.

This direction explores separate feature extraction pathways for structural and chromatic information, followed by feature fusion.

It represents a subsequent research direction motivated by the limitations observed in the initial classification experiments.

## Evaluation

The project evaluates models using:

- Shape Accuracy
- Color Accuracy
- Joint Attribute Accuracy
- Precision, Recall, and F1-score
- Confusion Matrices
- Training and Validation Loss
- Generalization performance across seen and unseen combinations
- Color–shape shortcut analysis

## Technologies

- Python
- PyTorch
- Torchvision
- NumPy
- Pandas
- PIL
- Matplotlib
- Scikit-learn
- Kaggle Notebooks
- Git and GitHub

## Project Structure

```text
Beyond-Combinations/
├── configs/
├── notebooks/
│   ├── 01_data_exploration.ipynb
│   ├── 02_data_preprocessing.ipynb
│   ├── 03_joint_classifier.ipynb
│   └── 04_factorized_classifier.ipynb
├── src/
├── results/
│   ├── joint_classifier/
│   ├── factorized_classifier/
│   ├── figures/
│   └── metrics/
├── reports/
├── .gitignore
├── README.md
└── requirements.txt
```

## Experimental Results

The Factorized Classifier evaluation outputs are available in [`results/factorized_classifier/`](results/factorized_classifier/).

The directory includes:

- `factorized_counterfactual_results.csv` and `.json`
- `factorized_detailed_metrics.csv` and `.json`
- `factorized_experiment_summary.json`
- `factorized_shape_by_color.csv`
- `factorized_shortcut_analysis.csv`
- `factorized_shortcut_summary.json`

These files preserve detailed evaluation metrics, counterfactual analysis, and the observed shortcut-learning behavior.

## Development Status

The initial experimental phase includes:

- Dataset exploration and preprocessing.
- Joint Classification baseline implementation and evaluation.
- Factorized Multi-Head Classifier implementation and evaluation.
- Detailed evaluation on seen and unseen combinations.
- Counterfactual and color–shape shortcut analysis.
- Exporting and organizing experimental results.

The initial experiments reveal that factorized prediction heads alone are insufficient to ensure compositional generalization.

The next research direction is to investigate more explicit structural and chromatic representation learning strategies and evaluate whether they can reduce reliance on spurious attribute correlations.

## Author

**Maram Ashraf Ellain**

Bachelor of Artificial Intelligence  
Al-Zaytoonah University of Jordan
