
# Beyond Combinations
### Investigating Visual Generalization to Unseen Attribute–Object Combinations 

## Overview

Beyond Combinations is a Deep Learning research project investigating visual compositional generalization: the ability of a model to recognize combinations of visual attributes that were not observed together during training.

Using the CLEVR-CoGenT dataset, the project examines how Convolutional Neural Networks (CNNs) learn and represent object attributes, with a particular focus on shape and color.

Beyond conventional classification approaches, the research explores whether explicitly separating structural and chromatic visual information can improve generalization to unseen shape–color combinations.

For example, a model may observe red cubes, blue cubes, and blue cylinders during training, then be evaluated on a red cylinder—a combination it has never encountered.

## Research Objectives

- Investigate the generalization limitations of conventional visual classification models.
- Compare joint classification with factorized multi-task classification.
- Explore separate representations of structural and chromatic visual information.
- Investigate feature fusion strategies for combining structural and color representations.
- Evaluate whether disentangling these visual characteristics improves recognition of unseen attribute combinations.
- Analyze model behavior, classification errors, and generalization performance across seen and unseen combinations.

## Dataset

**CLEVR-CoGenT (Compositional Generalization Test)**

CLEVR-CoGenT is a synthetic visual dataset designed to evaluate compositional generalization under controlled changes in object attributes.

The project uses object-level image crops and their corresponding metadata, derived from CLEVR-CoGenT.

The experimental setup includes:

- **Condition A:** Training and validation samples containing the combinations observed during training.
- **Condition B:** Evaluation samples containing selected unseen shape–color combinations.

The dataset includes three object shapes:

- Cube
- Cylinder
- Sphere

And eight object colors.

Object attributes are extracted from the corresponding metadata and scene annotations.

Dataset source: [CLEVR – Stanford University](https://cs.stanford.edu/people/jcjohns/clevr/)

## Research Approach

The project investigates multiple modeling approaches to study how visual representations affect compositional generalization.

### Model A – Joint Classifier

A CNN that predicts each shape–color combination as a separate class.

This model serves as a baseline for evaluating the limitations of conventional joint classification when encountering unseen combinations.

### Model B – Factorized Multi-Head Classifier

A shared CNN backbone with two independent prediction heads:

- **Shape Head:** Predicts one of three object shapes.
- **Color Head:** Predicts one of eight object colors.

By learning shape and color independently, this approach aims to reduce reliance on memorized shape–color combinations.

### Model C – Structural and Chromatic Representation

An exploratory architecture investigating the separation of two complementary types of visual information:

- **Structural Representation:** Captures object geometry, shape, contours, and spatial structure.
- **Chromatic Representation:** Captures color-related information and appearance characteristics.

The proposed approach explores separate feature extraction pathways for structural and chromatic information, followed by feature fusion for joint representation learning.

This direction aims to investigate whether explicitly modeling these complementary visual characteristics can improve generalization to unseen attribute combinations.

## Evaluation

The models will be evaluated on seen and unseen combinations using:

- Shape Accuracy
- Color Accuracy
- Joint Attribute Accuracy
- Precision, Recall, and F1-score
- Confusion Matrices
- Training and Validation Loss
- Generalization Gap between seen and unseen combinations

Comparative experiments will examine the strengths and limitations of each modeling approach.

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
├── src/
├── results/
│   ├── figures/
│   └── metrics/
├── reports/
├── .gitignore
├── README.md
└── requirements.txt
```

## Development Status

The project is currently in the experimental model-building stage.

The initial joint classification baseline is under development. Factorized classification and structural–chromatic representation experiments are planned as subsequent stages.

## Author

**Maram Ashraf Ellain**

Bachelor of Artificial Intelligence  
Al-Zaytoonah University of Jordan
