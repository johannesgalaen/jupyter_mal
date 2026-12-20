# Jupyter Notebook Cookiecutter Template

A personal Cookiecutter template for Jupyter notebook data analysis projects that makes good habits automatic — sensible project structure, centralised path management, consistent plotting defaults, data loading helpers, and automatic Git initialization from the first command.

---

## Requirements

- Python 3.9+
- [cookiecutter](https://cookiecutter.readthedocs.io/) — install with pip or Homebrew:

```bash
pip install cookiecutter
# or
brew install cookiecutter
```

---

## Usage

Using the shell alias (configured in `~/.zshrc`):

```bash
ny-jupyter
```

Or run `cookiecutter` directly against the local template:

```bash
cookiecutter /Users/johannesgalaen/Prosjekter/templates/jupyter_mal
```

Or directly from GitHub:

```bash
cookiecutter gh:johannesgalaen/jupyter_mal
```

You will be prompted for the following:

| Prompt | Default | Description |
|---|---|---|
| `project_name` | `My Data Project` | Human-readable project name |
| `project_slug` | *(auto-derived)* | Directory name (spaces → underscores, lower-cased) |
| `author` | `Johannes Galåen` | Project author |
| `description` | `A short description of the project` | One-line project summary |
| `python_version` | `3.12` | Python version for the project |
| `profile` | `full` | `full` for the complete setup, `quick` for a minimal setup |

---

## Profiles

### `full` (recommended)

The complete project scaffold (automatically runs `git init`):

```
my_project/
├── notebooks/
│   ├── 01_exploration.ipynb   # Scratch pad — imports & paths pre-filled
│   ├── 02_analysis.ipynb      # Clean analysis notebook
│   └── archive/               # Old notebook versions
├── src/
│   ├── config.py              # Central path management
│   ├── plotting.py            # rcParams defaults + save_fig()
│   └── data_loaders.py        # load_csv() and save_processed()
├── data/
│   ├── raw/
│   └── processed/
├── outputs/
│   └── figures/
├── requirements.txt
├── CHANGELOG.md
├── .gitignore
└── README.md
```

### `quick`

A minimal setup — notebooks and data folders only. Removes `src/`, `notebooks/archive/`, `02_analysis.ipynb`, `data/processed/`, `CHANGELOG.md`, and `.gitignore`.

---

## What you get

- **`src/config.py`** — `find_data()` locates data files in `data/raw/` first and falls back to `~/data`; `PROCESSED` and `FIGURES` path constants keep notebook paths consistent regardless of where a notebook is opened from.
- **`src/plotting.py`** — Applies sensible matplotlib `rcParams` defaults and provides a `save_fig()` helper that prefixes figures with today's date.
- **`src/data_loaders.py`** — `load_csv()` and `save_processed()` thin wrappers that use the central config paths.
- **Pre-filled notebooks** — `01_exploration.ipynb` and `02_analysis.ipynb` open with standard imports, path setup, and documentation headers already written.
- **Standard data science stack** — `requirements.txt` includes `jupyterlab`, `ipykernel`, `pandas`, `numpy`, `matplotlib`, `seaborn`, `scikit-learn`, `scipy`, and `openpyxl`.

---

## Credits

Adapted from Andy McDonald's original template:
- [Part 1: The Project Structure That Makes Good Jupyter Notebook Habits Automatic](https://medium.com/p/5b396b9cadda)
