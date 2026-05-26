# Introduction to Pandas and Numpy

This repository introduces Pandas and NumPy, the two libraries that base most data work in Python.

## Learning Objectives

By the end of this repo, you will:

- Explain why Pandas and NumPy are foundational tools for data scientists
- Use Pandas DataFrames and NumPy arrays to load, inspect, and transform data
- Combine datasets with concatenation, merges, and joins
- Perform exploratory data analysis (EDA) on a new dataset
- Produce basic plots to surface patterns and communicate findings
- Work with date and time data using Pandas datetime functionality

## Repository Structure

| File / Folder | Description |
|---|---|
| [`1_Pandas/01_Introduction_to_Pandas.ipynb`](1_Pandas/01_Introduction_to_Pandas.ipynb) | First contact with `Series`, `DataFrame`, indexing, and `.loc` / `.iloc` |
| [`1_Pandas/02_Pandas_Practice_Functionalities.ipynb`](1_Pandas/02_Pandas_Practice_Functionalities.ipynb) | Hands-on exercises on selection, filtering, and aggregation |
| [`1_Pandas/03_Introduction_to_Visualization.ipynb`](1_Pandas/03_Introduction_to_Visualization.ipynb) | Basic plotting with Pandas and Matplotlib |
| [`1_Pandas/04_More_Pandas_Practice.ipynb`](1_Pandas/04_More_Pandas_Practice.ipynb) | Deeper practice on transformations and visualizations |
| [`1_Pandas/05_Even_More_Pandas_Practice.ipynb`](1_Pandas/05_Even_More_Pandas_Practice.ipynb) | An end-to-end EDA exercise on a real dataset |
| [`2_Numpy/01_Introduction_to_Numpy.ipynb`](2_Numpy/01_Introduction_to_Numpy.ipynb) | NumPy arrays, dtypes, shapes, and vectorized operations |
| [`2_Numpy/02_Numpy_Practice.ipynb`](2_Numpy/02_Numpy_Practice.ipynb) | Exercises on slicing, broadcasting, and reductions |
| [`3_More_Pandas/01_Datetime.ipynb`](3_More_Pandas/01_Datetime.ipynb) | Parsing, resampling, and working with date and time data |
| [`3_More_Pandas/02_Combining_Dataframes.ipynb`](3_More_Pandas/02_Combining_Dataframes.ipynb) | Concatenation, merges, and joins |
| [`3_More_Pandas/The_Last_Pandas_Practice.ipynb`](3_More_Pandas/The_Last_Pandas_Practice.ipynb) | Capstone Pandas exercises bringing the topics together |
| [`Live_session.ipynb`](Live_session.ipynb) | Notebook used during the live coding session |
| [`data/`](data/) | CSV datasets used by the notebooks (`abalone`, `iris`, `bike_share`, `seattle-weather`, `winequality`) |
| [`images/`](images/) | Images embedded in the notebooks |

## Setup

### 1. Create the repository from the template

Click **Use this template** on GitHub.

When creating the repository:

- Set yourself as the **Owner**
- Choose a repository name
- Enable **Include all branches**
- Click **Create repository**

> [!IMPORTANT]
> If you are working in pairs or groups, only **one person** should complete this step.

---

### 2. Add collaborators (pairs/groups only)

If working with teammates:

1. Open the repository on GitHub
2. Go to **Settings → Collaborators**
3. Add your teammates as collaborators
4. Share the repository link with your team

---

### 3. Clone and set up the repository

Copy the SSH URL from the **Code** button on GitHub, then run:

```bash
git clone git@github.com:<your-username>/ds-pandas-numpy.git
cd ds-pandas-numpy
uv sync
```

---

### 4. Activate the virtual environment

#### macOS / Linux

```bash
source .venv/bin/activate
```

#### Windows (PowerShell)

```powershell
.venv\Scripts\Activate.ps1
```

#### Windows (Git Bash)

```bash
source .venv/Scripts/activate
```
