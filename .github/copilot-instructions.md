# Copilot Instructions for DS2 Workspace

## Project Overview
This workspace contains Jupyter notebooks focused on data science and machine learning workflows. The primary file is `4.0-Multiple+Linear+Regression.ipynb`, which demonstrates multiple linear regression analysis.

## Key Patterns & Conventions
- **Notebook-centric workflow:** All code, data exploration, and results are contained within Jupyter notebooks. There are no standalone Python scripts or modules.
- **Data Science Stack:** Use standard Python libraries such as `pandas`, `numpy`, `matplotlib`, and `scikit-learn` for data manipulation, visualization, and modeling.
- **Cell Structure:** Each notebook cell should be self-contained and runnable independently. Import statements are often repeated in relevant cells for clarity and reproducibility.
- **Documentation:** Use markdown cells to explain code, results, and methodology. Prioritize clear, concise explanations for each analysis step.

## Developer Workflows
- **Environment Setup:** Ensure all required packages are installed in the notebook kernel. Use `%pip install` or `%conda install` in a code cell if a package is missing.
- **Running Code:** Execute cells sequentially for reproducible results. Restart the kernel and rerun all cells if you encounter inconsistent state or errors.
- **Adding Features:** Add new analysis steps as additional cells. Clearly document the purpose and outcome of each step in adjacent markdown cells.

## Integration & Dependencies
- **No external APIs or services** are integrated; all data and computation are local to the notebook.
- **Data Files:** If data files are required, place them in the same directory as the notebook and reference them with relative paths.

## Example Patterns
- **Importing libraries:**
  ```python
  import pandas as pd
  import numpy as np
  from sklearn.linear_model import LinearRegression
  ```
- **Loading data:**
  ```python
  df = pd.read_csv('data.csv')
  ```
- **Model training:**
  ```python
  model = LinearRegression()
  model.fit(X, y)
  ```

## Key Files
- `4.0-Multiple+Linear+Regression.ipynb`: Main notebook for multiple linear regression analysis.

## AI Agent Guidance
- Focus on notebook cell edits and markdown explanations.
- Suggest best practices for reproducibility and clarity in data science workflows.
- Do not introduce new scripts or modules unless explicitly requested.
