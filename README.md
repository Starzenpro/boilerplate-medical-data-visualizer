# Medical Data Visualizer

This is the boilerplate for the Medical Data Visualizer project. Instructions for building your project can be found at https://www.freecodecamp.org/learn/data-analysis-with-python/data-analysis-with-python-projects/medical-data-visualizer

## Run locally

Use Python 3.11. In a virtual environment, install the pinned plotting
dependencies with `python -m pip install -r requirements.txt`. From the
project directory, run `python -m unittest -v test_module`, then
`python main.py` to generate `catplot.png` and `heatmap.png`.

## Dataset and method

The included `medical_examination.csv` supplies the example observations.
The code derives an overweight indicator from height and weight, then converts
cholesterol and glucose categories into normal or above-normal indicators.
The categorical plot compares counts by cardiovascular outcome. The heatmap
omits observations with inconsistent blood pressure and trims the outer
height and weight percentiles before computing correlations.

- `catplot.png` shows binary indicator counts by outcome group.
- `heatmap.png` shows pairwise correlations after filtering.

The pinned environment and headless CI run four existing tests and verify
both PNG outputs. This is an educational analysis. The plots do not establish
causation or provide individual medical recommendations.
