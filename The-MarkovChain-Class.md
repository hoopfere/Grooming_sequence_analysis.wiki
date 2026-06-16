MarkovChain — Detailed Documentation
===================================

This page documents the MarkovChain class and related helpers in MarkovChain.py. It's intended for the project Wiki and for users who need a deeper understanding of the API, data expectations, internals, and troubleshooting.

Table of contents
- Overview
- CSV input specification
- Class constructor and attributes
- Key public methods (usage + examples)
- Internal helpers and behavior notes
- Entropy calculation details
- Visualization utilities
- Edge cases and robustness
- Examples and recipes
- Testing and debugging tips

Overview
--------
MarkovChain processes behavioral event logs (one CSV listing many recordings) and produces per-recording and population-level Markov transition matrices. It supports frequency (counts) matrices, normalized probability matrices, sequence extraction, entropy estimation per recording, heatmap and graph visualizations, and a small export helper for summaries.

CSV input specification
-----------------------
The input CSV must contain at minimum the following columns (header names are case-sensitive in the current code):
- file: an identifier (string) naming the recording or video.
- behavior: the behavior label (string). The code ignores rows where behavior == "class_all_grooming".
- start_time: numeric start time (float or int) in seconds (or any consistent unit).
- duration: numeric duration (float or int) in the same units as start_time.

Each row represents a single annotated event. Inter-event gaps are computed with start_time_next - start_time - duration.

The implementation appends a synthetic state named "stand" to represent gaps between events (interbout periods). Ensure your CSV does not already use the literal label "stand" with a meaning that conflicts.

Constructor and main attributes
-------------------------------
Signature:

MarkovChain(filepath: str, name: Optional[str] = None)

- filepath: path to the CSV described above (can be relative to repo root).
- name: optional label used in plotting and summaries (defaults to the file basename).

Attributes created on init:
- dfs: list[pd.DataFrame] — per-file event tables (sorted by start_time)
- filenames: list[str] — unique file identifiers from the CSV
- behavior_vals: list[str] — ordered list of behavior labels (includes "stand"), with "class_all_grooming" removed
- markov_shape: tuple (B, B) where B = number of behavior_vals
- probability_list: list[pd.DataFrame] — per-file transition probability matrices (index/columns = behavior_vals)
- frequency_list: list[pd.DataFrame] — per-file transition count matrices
- sequence_list: list[pd.DataFrame] — per-file sequence tables with columns: treatment, curr_behavior, next_behavior, duration
- entropy_vals: list[float] — per-file entropy estimates
- mean_entropy, std_entropy: floats summarizing entropy over files

Key public methods
------------------
All methods return pandas DataFrames or matplotlib/NetworkX objects where described.

- _reorder_behavior_vals(new_order: list[str])
  Reorder behavior_vals in-place and rebuilds dependent matrices (calls _update_chain()). Provide a full ordering that includes every behavior present in the chain.

- sum_markovs() -> pd.DataFrame
  Returns the summed frequency (count) matrix across all files. Useful for inspecting global counts before normalizing.

- mean_markovs(freq: bool = False) -> pd.DataFrame
  If freq==False (default) returns the population mean transition probability matrix (rows normalized to sum to 1). If freq==True returns the summed frequency matrix as a DataFrame.

- get_interbout() -> list[int]
  Returns a flattened list of all inter-event gaps across files (start_time_next - start_time - duration). Useful for choosing delta thresholds to classify gaps as "stand".

- show_markov_heatmap(show_stand: bool = True) -> matplotlib.axes.Axes
  Returns a seaborn heatmap Axes object displaying mean_markovs(). If show_stand==False drops the "stand" row and column for clarity.

- show_markov_graph(hide_stand: bool = False, title: str = "Markov Chain Graph") -> None
  Builds and shows a NetworkX directed graph using mean_markovs(). Edges with probability below a hard threshold (0.05) are omitted. Visual step sizes and edge widths are controlled internally.

- export_summary() -> pd.DataFrame
  Returns a DataFrame with three columns: treatment (the MarkovChain name), filenames, entropies (per-file entropy)

Internal helpers and behavior notes
----------------------------------
- _csv_to_dfs(filepath) -> (list[pd.DataFrame], list[str])
  Reads the CSV and groups rows by the "file" column into sorted DataFrames. If a file has no rows (edge-case), a single-row DataFrame with behavior "stand" and zero duration is used as a placeholder.

- _df_to_markov(data, delta=1, counts=False) -> pd.DataFrame
  For a single file DataFrame, computes a BxB frequency matrix by walking consecutive events. The logic:
    * If (start_next - start_curr) > duration_curr + delta OR current == next, it is treated as a gap and represented by incrementing (curr -> stand) and (stand -> next).
    * Else a direct transition (next -> curr) is incremented.
  If counts==False the frequency matrix is row-normalized into probabilities (NaNs -> 0).

- _df_to_sequence(data, delta=1) -> pd.DataFrame
  Produces a sequence of behaviors and durations, explicitly inserting "stand" rows when the gap between events exceeds delta. Returns DataFrame with columns: treatment, curr_behavior, next_behavior, duration.

- _flatten_df_helper(df) and _flattened_df()
  Convert a single matrix DataFrame into a single-row, wide DataFrame with columns of the form "source_target" and combine all probability matrices into a stacked DataFrame. Useful for regression and embedding inputs.

Entropy calculation
-------------------
Entropy is computed per-file in _update_entropy() following the approach from "Estimating the Entropy Rate of Finite Markov Chains With Application to Behavior Studies" (2019). The implementation:
- state_entropy for each state i: -sum_j P_ij * log(P_ij)
- stationary distribution: estimated from counts by normalizing column-sums of the frequency matrix
- chain entropy: sum_i stationary_dist[i] * state_entropy[i]

Notes:
- log(0) is guarded using np.errstate and np.nan_to_num so transitions with zero prob don't contribute.
- Stationary distribution is approximated by counts across observations; for small samples this may be noisy.

Visualization utilities
-----------------------
- Heatmap: show_markov_heatmap uses seaborn.heatmap; returned Axes can be further customized before saving using standard matplotlib functions.
- Graph: show_markov_graph builds a NetworkX DiGraph. Edges are added for transitions with probability above 0.05. Positions use nx.circular_layout and edges are drawn with curved connection style for readability.

Edge cases and robustness
-------------------------
- Missing or malformed CSV: pd.read_csv will raise; catch upstream and validate inputs before creating MarkovChain.
- Missing columns: accessing data["behavior"] etc. will raise KeyError. Validate CSV headers.
- Empty per-file data: becomes a placeholder DataFrame with a single "stand" event, preventing downstream index errors.
- Divisions by zero when normalizing rows are handled with np.nan_to_num.

Examples and recipes
--------------------
1) Build a chain and show heatmap:

from MarkovChain import MarkovChain
mc = MarkovChain("data/experiment.csv", name="control")
ax = mc.show_markov_heatmap()
fig = ax.get_figure()
fig.savefig("plots/mean_markov_control.png", dpi=150)

2) Prepare flattened data for PCA/TSNE embedding (outside the dashboard):

import numpy as np
X = np.array([np.reshape(df.values, len(mc.behavior_vals)**2) for df in mc.probability_list])
# then run PCA/TSNE from sklearn

3) Export summary CSV:

mc.export_summary().to_csv("data/summary.csv", index=False)

Testing and debugging tips
--------------------------
- Start by opening your CSV in pandas and checking dtypes: df.dtypes and df.head(). Ensure start_time and duration are numeric.
- If plotting fails with index errors, inspect mc.behavior_vals and the shape/indexes of individual matrices in mc.probability_list.
- Use get_interbout() to determine a sensible delta (gap) threshold for inserting "stand" events.

Extending or modifying behavior
-------------------------------
- The gap-handling logic uses a fixed delta argument (default 1). You can change delta at call-time by modifying _df_to_markov/_df_to_sequence calls or by adding a parameter to public wrapper methods.
- get_best_ordering() is an experimental utility that brute-forces permutations to minimize ordinal skips; it is incomplete and expensive for large state counts.

Contact / Issues
----------------
Open issues or pull requests in the repository for bug fixes, clarification requests, or proposed API changes.

Acknowledgements
----------------
Primarily designed for fly grooming/behavior sequence analysis and visualization. Built to integrate with the repository's Marimo dashboard code.
