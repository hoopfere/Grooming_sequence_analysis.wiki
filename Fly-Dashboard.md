Fly Dashboard (fly_dashboard.py)
=================================

This page documents the Marimo-based dashboard implemented in fly_dashboard.py. Intended for a GitHub Wiki — explains purpose, how to run it, the interactive widgets, and troubleshooting.

Overview
--------
fly_dashboard.py is a Marimo application that:
- Loads MarkovChain objects from CSV datasets in the repository data/ directory.
- Lets the user compare two datasets (treatments) side-by-side.
- Produces mean Markov heatmaps, per-individual Markov heatmaps, entropy KDE plots, and embeddings (PCA or t-SNE) of flattened matrices.

Requirements
------------
- Python 3.8+
- Packages used by the app: marimo, pandas, numpy, seaborn, matplotlib, altair, scikit-learn, wigglystuff (SortableList), statsmodels (optional for regression), networkx (for MarkovChain graphing)

Install example
----------------
pip install pandas numpy seaborn matplotlib altair scikit-learn marimo statsmodels networkx wigglystuff

Files and paths
---------------
- fly_dashboard.py — the application entrypoint and Marimo cells.
- data/ — expected to exist in repo root and contain CSV datasets used by MarkovChain.
- MarkovChain.py — module providing MarkovChain class used by the dashboard. Ensure it is importable from the same working directory.

How it works (high level)
-------------------------
1. The app enumerates files in data/ and presents two dropdowns to select dataset files for comparison.
2. Each selected CSV is loaded into a MarkovChain instance (one per dataset).
3. The dashboard builds interactive UI elements to select behavior ordering, choose embedding method (PCA or t-SNE), and visualize results.
4. Visualizations include: a 3-panel heatmap (mean transition matrices for dataset1, dataset2, and their difference), an entropy KDE plot, and an Altair embedding chart of flattened matrices. Selecting a point in the embedding shows that individual's Markov heatmap.

Running the app
---------------
From the repository root:

marimo run fly_dashboard.py 

This starts the Marimo app. Open the URL shown in the console to interact with the dashboard.

Main UI components (cells)
--------------------------
The app defines several Marimo cells — the most important are summarized here.

1) Dataset selectors cell
- Reads files in data/ and exposes dropdowns:
  - choose dataset 1
  - choose dataset 2
- Defaults currently pick the 5th and 8th file (index 4 and 7). If fewer files exist, the code will raise IndexError; ensure data/ has at least 8 files or modify the defaults.
- Also provides text inputs for dataset labels and a radio selection for embedding method (PCA / t-SNE).

2) Chain builder cell
- Instantiates MarkovChain objects from the selected files:
  chain1 = MarkovChain(filepath="data/" + ds_dd1.value, name=ds_label1.value)
  chain2 = MarkovChain(filepath="data/" + ds_dd2.value, name=ds_label2.value)
- Provides a SortableList widget (from wigglystuff) to reorder behavior_vals for plotting.

3) Plotting cell (markovs, entropy, embeddings)
- plot_markovs(): creates a 1x3 matplotlib figure showing mean_markovs_new() (or mean_markovs) for chain1, chain2, and their difference. Ensure the MarkovChain provides mean_markovs_new or mean_markovs.
- plot_entropy(): kernel density estimate of the per-individual entropy values for both treatments.
- plot_embeddings(method="PCA", freq=False):
  - Flattens each per-individual matrix to a 1D vector (B*B where B = number of behaviors) and runs PCA or TSNE to 2D.
  - Builds an Altair scatter chart of the embedding with points colored by treatment. Clicking a point selects and displays that individual's Markov matrix.

4) Selected individual heatmap cell
- When a point in the embedding is selected, the cell computes the corresponding index into chain1.probability_list + chain2.probability_list and draws a seaborn heatmap for that individual's transition matrix.
- The cell uses mo.stop(len(chart.value) == 0) to avoid running when no selection is made.

5) Regression data export cell
- Concatenates flattened probability matrices from both chains and writes to data/regression_data_heatstress.csv for downstream regression.

Common failure modes and troubleshooting
---------------------------------------
- Missing data/ directory or too-few files
  - The dataset-selector cell assumes at least 8 files exist (defaults index 4 and 7). If data/ has fewer files, the default value references will raise an IndexError. Fix by either adding files or editing the code to use safe defaults.

- CSV input format problems
  - MarkovChain expects columns: file, behavior, start_time, duration. If any are missing or not numeric where expected you will get KeyError or type errors. Validate CSVs with pandas.read_csv and df.head() before using.

- Missing optional packages
  - PCA/TSNE require scikit-learn. Embedding visualization requires altair. Install missing packages with pip.

- Inconsistent behavior lists between chains
  - Many plotting functions assume a consistent behavior_vals ordering and size across chains. If one chain has different states, you may get shape or index errors. Reorder or harmonize behavior labels before plotting.

- Selection and index errors for per-individual matrices
  - The embedding selection maps to an index into chain1.probability_list + chain2.probability_list using chart.value.index[0]. If ordering or lengths differ, selection can be out-of-range. Ensure both chains have the expected number of per-individual matrices.

Recommended safe edits
----------------------
To make the dashboard safer and more robust, consider:
- Replace hard-coded dropdown default indices with safe-choice logic (pick first/last element or empty string if list is short).
- Validate data/ contents and show friendly UI messages when no files are found.
- Wrap MarkovChain instantiation in try/except and display a helpful message on failure.
- Align and reindex mean_markovs matrices to a common index before plotting to prevent shape mismatches.

Developer notes
---------------
- The dashboard imports MarkovChain from MarkovChain.py; keep API compatibility when changing MarkovChain.
- For unit testing, factor plotting code into functions that accept data (DataFrames) rather than producing figures directly; this makes logic easier to test.
- The dashboard is built as a linear set of Marimo cells — reordering or refactoring cells is fine if you keep dependency injection correct (cells take their inputs as arguments).

Examples
--------
- Run the app and choose two CSVs in data/. Reorder behaviors to a biologically meaningful order, then inspect the difference heatmap for treatment effects.
- Export the regression CSV (data/regression_data_heatstress.csv) and run a statsmodels analysis externally.

Contributing
------------
- If you modify the CSV format, update both MarkovChain and fly_dashboard documentation.
- Prefer small, testable changes. Add unit tests where possible for data transformation functions.