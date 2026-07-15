# GEORGE: Robust Learning under Spurious Correlations
Investigating GEORGE method for addressing spurious correlations in MNIST dataset

This repository contains an implementation of the GEORGE pipeline on SpuCoMNIST.

## Pipeline

1. Train an ERM model.
2. Infer groups using GEORGE clustering.
3. Retrain using group-balanced optimization.

## Results (using 80% strength spurious correlations)

| Method | Average Accuracy | Worst Group Accuracy |
|---|---:|---:|
| ERM | 81.12% | 38.24% |
| GEORGE | 94.87% | 87.88% |

The results show that GEORGE significantly improves worst-group performance by reducing reliance on spurious correlations.
