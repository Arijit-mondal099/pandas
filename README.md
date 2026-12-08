# Pandas Learning Project

A hands-on collection of Jupyter notebooks for learning data manipulation and analysis with [pandas](https://pandas.pydata.org/). Each notebook focuses on one core concept and combines short explanations with runnable examples.

## Topics Covered

| Notebook | Topic |
| --- | --- |
| [`src/series.ipynb`](src/series.ipynb) | Creating and working with pandas `Series` |
| [`src/data_frames.ipynb`](src/data_frames.ipynb) | Building `DataFrame`s from dicts and lists, indexing, adding/removing columns |
| [`src/operations.ipynb`](src/operations.ipynb) | Inspecting data with `shape`, `columns`, `info()`, and `describe()` |
| [`src/missing_data.ipynb`](src/missing_data.ipynb) | Detecting, counting, and dropping missing (`NaN`) values |
| [`src/groupby_aggregation.ipynb`](src/groupby_aggregation.ipynb) | Grouping data and computing aggregates |
| [`src/merging_joining_concatination.ipynb`](src/merging_joining_concatination.ipynb) | Inner, left, right, and outer merges; concatenation |
| [`src/pivot_tables.ipynb`](src/pivot_tables.ipynb) | Summarizing data with `pivot_table` |
| [`src/feature_extraction.ipynb`](src/feature_extraction.ipynb) | Deriving new columns from existing data with `apply` |
| [`src/cuuntries.ipynb`](src/cuuntries.ipynb) | Exploring a real-world countries dataset |

## Project Structure

```
pandas/
├── main.py                 # Minimal entry point
├── pyproject.toml          # Project metadata and dependencies
├── requirements.txt        # Pip-compatible dependency list
├── uv.lock                 # Locked dependency versions (uv)
└── src/
    ├── *.ipynb             # Learning notebooks
    └── data/
        ├── anime.csv       # Anime rankings dataset
        └── countries.csv   # Country statistics dataset
```

## Getting Started

### Prerequisites

- Python **3.14+** (see `.python-version`)
- [uv](https://docs.astral.sh/uv/) (recommended) or `pip`
- Jupyter Notebook, JupyterLab, or VS Code with the Jupyter extension

### Setup with uv

```bash
# From the project root
uv sync
```

### Setup with pip

```bash
python -m venv .venv
# Windows (PowerShell)
.venv\Scripts\Activate.ps1
# macOS / Linux
source .venv/bin/activate

pip install -r requirements.txt
```

## Running the Notebooks

Start Jupyter from the project root and open any notebook in `src/`:

```bash
jupyter notebook
```

Or open the notebooks directly in VS Code and select the project's virtual environment as the kernel.

> **Note:** The notebooks read CSV files with relative paths such as `data/countries.csv`, so they expect to be run from inside the `src/` directory (Jupyter sets the working directory to the notebook's folder automatically).

The `main.py` entry point is a minimal placeholder:

```bash
uv run main.py
# or
python main.py
```

## Datasets

- **`src/data/countries.csv`** — Country-level statistics including population, GDP, life expectancy, democracy scores, and more.
- **`src/data/anime.csv`** — Anime rankings with titles, scores, and metadata.

Both datasets are used to practice real-world selection, sorting, aggregation, and feature extraction.

## Dependencies

- [pandas](https://pandas.pydata.org/) — data manipulation and analysis
- [NumPy](https://numpy.org/) — numerical computing
- [ipykernel](https://ipython.org/) — Jupyter kernel for running the notebooks

## License

This project is intended for educational purposes.
