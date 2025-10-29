# Kernel PCA 

This repository contains a Jupyter Notebook demonstrating Kernel Principal Component Analysis (Kernel PCA) on the `Wine.csv` dataset. The notebook shows how to apply Kernel PCA for dimensionality reduction and then train a simple classifier to compare performance before and after dimensionality reduction.

## Contents

- `kernel_pca.ipynb` — Jupyter Notebook with the Kernel PCA walkthrough, visualizations, and model training.
- `Wine.csv` — Dataset used in the notebook.

## What this demonstrates

- Loading and exploring a tabular dataset (Wine).
- Applying Kernel PCA (non-linear dimensionality reduction).
- Visualizing the transformed features.
- Training and evaluating a simple classifier (as shown in the notebook) using the reduced features.

## Requirements

Recommended Python packages (you can install them via `pip`):

- numpy
- pandas
- scikit-learn
- matplotlib
- seaborn
- jupyter

A minimal `requirements.txt` is included in the project.

## Quick start (Windows / PowerShell)

1. (Optional) Create and activate a virtual environment:

```powershell
python -m venv .venv; .\.venv\Scripts\Activate.ps1
```

2. Install dependencies:

```powershell
python -m pip install -r requirements.txt
```

3. Launch Jupyter Notebook and open `kernel_pca.ipynb`:

```powershell
jupyter notebook kernel_pca.ipynb
```

Or open the notebook directly in VS Code if you prefer.

## Notes on reproduction

- The notebook reads `Wine.csv` from the repository root. Keep the CSV in the same folder as the notebook (already included).
- If you want deterministic model results, set random seeds inside the notebook where applicable (e.g., `random_state` for scikit-learn estimators).

## Suggested next steps before publishing to GitHub

- Add a `.gitignore` (recommended: ignore virtual environment dir, .ipynb_checkpoints, and large dataset files if any).
- Add a `LICENSE` (MIT is a common permissive choice) and update the README license section if you add one.

## License

This repository does not include an explicit license. Consider adding an open-source license (for example, MIT) if you plan to publish publicly.

