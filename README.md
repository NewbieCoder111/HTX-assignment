# HDB Resale Price Prediction and Link Analysis

This project uses machine learning and graph-based methods to analyse and predict HDB resale prices.

## Setup

1.  Install Python and the required libraries:

    ```bash
    pip install -r requirement.txt
    ```

    Install `pyg-lib` separately if it is not already installed:

    ```bash
    pip install pyg-lib --no-index --only-binary=:all: -f https://data.pyg.org/whl/torch-2.6.0+cu126.html
    ```

2.  The project files are organisedas follows:

    ``` text
    HTX assignment/
    ├── requirement.txt
    ├── README.md
    ├── Input data/       # HDB resale CSV files
    ├── Models/           # Saved models
    |__ Slides/
    └── Notebooks/
        ├── Model Prediction Task.ipynb
        └── Link Analysis Task.ipynb
    ```

## Running the code

1.  Launch JupyterLab using `jupyter lab`.
2.  Open either notebook in the `Notebooks/` folder.
3.  Run all cells sequentially from top to bottom.

-   **Model Prediction Task:** Random Forest and XGBoost for resale
    price prediction.
-   **Link Analysis Task:** KNN graph construction, PageRank analysis
    and GNN prediction.

The Random Forest and XGBoost model running code should be uncommented if there is a need to review the model performance.

Results and evaluation metrics are displayed directly in the notebooks.
