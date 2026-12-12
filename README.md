# Machine Learning Notebooks

A small collection of introductory machine-learning notebooks using pandas and scikit-learn.

## Project overview

- **Intro-to-ML.ipynb** - Loads and explores the video game sales dataset.
- **music-recommendation.ipynb** - Trains a decision-tree classifier that predicts a music genre from a person's age and binary gender value.

The repository also contains generated model artifacts:

- `music-recommender.joblib` - Serialized scikit-learn model.
- `music-recommender.dot` - Graphviz representation of the decision tree.
- `music.csv` - Music preference training data.
- `vgsales.csv` - Video game sales data.
- `archive.zip` - Compressed copy of `vgsales.csv`.

## Requirements

- Python 3.9 or newer
- pip
- JupyterLab or Jupyter Notebook

Install the Python dependencies with:

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

On Windows, activate the virtual environment with:

```powershell
.venv\Scripts\activate
```

## Running the notebooks

Start Jupyter from the project directory:

```bash
jupyter lab
```

Open `Intro-to-ML.ipynb` or `music-recommendation.ipynb`.

For a one-off notebook server:

```bash
jupyter notebook
```

Run all cells from the top so that datasets, variables, and models are initialized in the expected order.

## Notebooks

### Intro to ML

`Intro-to-ML.ipynb` reads `vgsales.csv` into a pandas DataFrame and displays its contents and summary statistics. The dataset includes game name, platform, release year, genre, publisher, and regional/global sales.

### Music recommendation

`music-recommendation.ipynb` uses `age` and `gender` as input features and `genre` as the target. It demonstrates:

- Loading data with pandas
- Separating features and labels
- Creating a `DecisionTreeClassifier`
- Exporting the tree to Graphviz DOT format
- Loading and saving a model with joblib

The data split, model fit, accuracy check, serialization, and prediction cells are intentionally present as commented examples in the notebook.

To visualize `music-recommender.dot`, install Graphviz and run:

```bash
dot -Tpng music-recommender.dot -o music-recommender.png
```

## Dataset information

### `music.csv`

| Column | Description |
|---|---|
| `age` | Age in years |
| `gender` | Binary gender feature |
| `genre` | Target music genre |

### `vgsales.csv`

The dataset contains 16,598 video game sales records and includes rank, title, platform, release year, genre, publisher, regional sales, and global sales.

## Project structure

```text
.
├── Intro-to-ML.ipynb
├── music-recommendation.ipynb
├── music.csv
├── vgsales.csv
├── archive.zip
├── music-recommender.dot
├── music-recommender.joblib
├── requirements.txt
└── README.md
```
