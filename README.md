# Quantum Machine Learning — Variational Quantum Classifier

## Overview

This project explores Quantum Machine Learning (QML) by implementing a Variational Quantum Classifier (VQC) using PennyLane.

The objective is to build a quantum machine learning classifier, compare it with a classical machine learning model, and investigate their performance on a binary classification problem.

A classical Logistic Regression model is used as the baseline, while a hybrid quantum-classical Variational Quantum Classifier is implemented using a quantum circuit simulator.

## Project Objectives

- Understand the fundamentals of quantum computing and quantum machine learning.
- Encode classical data into quantum states.
- Design and implement a variational quantum circuit.
- Train a quantum classifier using a classical optimizer.
- Implement a classical Logistic Regression classifier.
- Compare both models using classification metrics.
- Analyse training time and limitations of simulator-based quantum machine learning.

## Technologies and Libraries

- Python
- PennyLane
- NumPy
- Pandas
- Scikit-learn
- Matplotlib
- Seaborn
- Google Colab

## Dataset

The experiment uses the Iris dataset from Scikit-learn.

Two classes are selected for binary classification:

- Class 0: Iris Setosa
- Class 1: Iris Versicolor

Two input features are used:

- Petal length
- Petal width

The experiment uses 100 samples, divided into 80 training samples and 20 testing samples.

## Methodology

### 1. Data Preparation

- Load the Iris dataset.
- Select two flower classes.
- Select two input features.
- Prepare training and testing datasets.
- Scale the features for model training.

### 2. Classical Machine Learning

A Logistic Regression classifier is implemented using Scikit-learn.

The model is trained and evaluated using:

- Accuracy
- Precision
- Recall
- F1-score
- Training time

### 3. Quantum Machine Learning

A Variational Quantum Classifier is implemented using PennyLane.

The quantum circuit uses:

- 2 qubits
- Angle Embedding for feature encoding
- 3 variational layers
- StronglyEntanglingLayers
- 18 trainable parameters
- Pauli-Z expectation value for measurement
- Adam optimizer
- 30 training epochs

The circuit is executed using PennyLane's `default.qubit` simulator.

### 4. Model Evaluation

Both models are evaluated using the same test dataset.

Their performance is compared through classification metrics, confusion matrices and training time.

## Experimental Results

The initial experiment produced the following results:

| Metric | Classical Logistic Regression | Quantum VQC |
|---|---:|---:|
| Accuracy | 1.00 | 1.00 |
| Precision | 1.00 | 1.00 |
| Recall | 1.00 | 1.00 |
| F1-score | 1.00 | 1.00 |
| Training time | 0.01365 s | 83.92771 s |

Both models correctly classified all 20 test samples.

The quantum model required substantially more training time in the simulator.

These results represent an initial experiment on a small and relatively simple dataset. They do not establish quantum advantage.

## Key Observations

- Both classifiers achieved perfect test accuracy in this experiment.
- Neither model demonstrated an accuracy advantage over the other.
- The quantum classifier required significantly more training time.
- Simulator-based execution does not demonstrate a speed advantage on quantum hardware.
- More experiments are needed to understand the effect of circuit architecture and noise.

## Repository Structure

```text
quantum-machine-learning/
│
├── quantum_ml_classifier.ipynb
├── classical_model_results.csv
├── quantum_trained_weights.csv
├── quantum_training_history.csv
├── classical_vs_quantum_comparison.csv
├── README.md
├── requirements.txt
├── .gitignore
└── LICENSE
```

## Limitations

- The dataset is small.
- Only two classes and two features are used.
- The selected classification problem is relatively easy.
- The quantum circuit runs on a classical simulator.
- Training time depends on the simulator and computing environment.
- The experiment does not demonstrate quantum computational advantage.
- The results require further validation across different random seeds and datasets.

## Future Research Directions

Planned investigations include:

1. Studying the effect of variational circuit depth.
2. Investigating the effect of qubit count.
3. Analysing the impact of quantum noise.
4. Studying optimization behaviour.
5. Testing model stability across different random seeds.
6. Exploring more challenging classification datasets.

## Conclusion

This project provides an implementation and initial experimental comparison of classical and quantum machine learning classifiers.

The results show that both models achieved perfect classification accuracy on the selected test samples, while the quantum simulator required substantially more training time.

The implementation provides a foundation for further investigation into variational quantum circuits, optimization and noise sensitivity.

## References

- [PennyLane Documentation](https://docs.pennylane.ai/)
- [Scikit-learn Documentation](https://scikit-learn.org/)
- [IBM Quantum Learning](https://learning.quantum.ibm.com/)
