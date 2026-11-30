# Intro2DS Group 3 — arXiv Project Reports

> **Course**: CSC14119 - Introduction to Data Science  
> **Group**: Group 3  

This repository contains Group 3's Jupyter Book documenting the arXiv data collection and LaTeX parsing project. The book presents the methods, datasets, and performance results for both milestones.

[Read the Jupyter Book on GitHub Pages](https://duynhat1705.github.io/Intro2DS-Group3-Report/) · [Pipeline source code and execution instructions](https://github.com/DuyNhat1705/Intro2DS-Group3-Source)

## Reports

| Milestone | Contents |
|---|---|
| [Report 1 — Data Crawling](Reports/Report1.ipynb) | arXiv entry discovery, versioned source downloads, reference metadata collection, and collection statistics and performance. |
| [Report 2 — Data Parsing and Standardization](Reports/Report2.ipynb) | Multi-file LaTeX parsing, document hierarchy, text and math normalization, cross-version deduplication, parsing coverage, and the CPU-only Colab benchmark. |

## Build the book locally

Use Python 3.12 and Node.js 20 to match the [GitHub Pages workflow](.github/workflows/deploy.yml). From the repository root, install the Python dependencies.

```bash
python -m pip install -r requirements.txt
```

The [Conda environment](intro2ds-report.yml) provides an alternative setup.

```bash
conda env create -f intro2ds-report.yml
conda activate report
```

Run the notebooks to regenerate their tables and figures, then build the HTML site. The build uses network access to load the book theme and its assets.

```bash
cd Reports
python -m jupyter nbconvert --to notebook --execute --inplace --ExecutePreprocessor.timeout=300 Report1.ipynb Report2.ipynb
jupyter-book build --html
```

The notebook execution refreshes the saved outputs. The HTML site is generated in `Reports/_build/html/`.

## Repository layout

| Path | Purpose |
|---|---|
| [Reports/](Reports/) | Book configuration, project introduction, and the two report notebooks. |
| [src/](src/) | Data loaders and functions that generate report tables and figures. |
| [statistics_data/](statistics_data/) | Collection statistics, tables, and run logs used by Report 1. |
| [statistics_parser/](statistics_parser/) | Parsing statistics, coverage data, and benchmark exports used by Report 2. |
