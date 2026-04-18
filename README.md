# Recommender System Tutorial

Beginner-to-intermediate Jupyter Notebook tutorial for university students on building recommender systems in Python.

## Overview

This project teaches the full recommendation pipeline step by step:

- Data loading and preprocessing
- Exploratory data analysis and visualization
- Content-based filtering (TF-IDF + cosine similarity)
- Collaborative filtering
- Memory-based collaborative filtering (user-user and item-item)
- Model-based collaborative filtering (matrix factorization with Surprise SVD)
- Evaluation (RMSE, MAE, Precision@K, Recall@K)
- Hybrid recommendations (content + collaborative)
- Optional advanced examples (PyTorch and implicit feedback)

## Notebook

Main tutorial notebook:

- [RecommenderSystems_Tutorial.ipynb](RecommenderSystems_Tutorial.ipynb)

The notebook is organized from introductory concepts to practical implementations and ends with student exercises.

## Datasets

The notebook automatically downloads and uses:

- MovieLens 100K (primary dataset)
- MovieLens 1M (additional exploration)

Downloaded files are stored in a local [data](data) folder when you run the notebook.

## Requirements

Core packages:

- pandas
- numpy
- matplotlib
- seaborn
- scikit-learn
- scikit-surprise

Optional packages:

- torch
- implicit

## Quick Start

1. Create and activate a virtual environment.
2. Install core dependencies.
3. Open and run the notebook top-to-bottom.

Example setup:

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
pip install "numpy<2" pandas matplotlib seaborn scikit-learn scikit-surprise
```

Optional advanced dependencies:

```bash
pip install torch implicit
```

Then open [RecommenderSystems_Tutorial.ipynb](RecommenderSystems_Tutorial.ipynb) in VS Code or JupyterLab and run all cells in order.

## What You Will Learn

After completing the tutorial, students should be able to:

- Explain main recommender system paradigms
- Build and compare multiple recommender approaches
- Evaluate recommendation quality with regression and ranking metrics
- Interpret model behavior through visualizations
- Understand when to use content-based, collaborative, or hybrid methods

## Troubleshooting

### Surprise import error with NumPy

If you see an error like `numpy.core.multiarray failed to import` when importing Surprise, reinstall compatible versions:

```bash
pip install --force-reinstall "numpy<2" scikit-surprise
```

Restart the notebook kernel and rerun all cells.

### Optional sections are skipped

The advanced PyTorch and implicit-feedback cells are designed to skip gracefully if those libraries are not installed.

## Repository Structure

- [README.md](README.md): project guide
- [RecommenderSystems_Tutorial.ipynb](RecommenderSystems_Tutorial.ipynb): full tutorial notebook
- [data](data): downloaded MovieLens datasets (created after running notebook)

## Notes for Instructors

- The notebook is beginner-friendly and includes explanations before code blocks.
- Sections can be taught independently (content-based, collaborative, evaluation, hybrid).
- The final exercise section can be used as homework or lab extension.
