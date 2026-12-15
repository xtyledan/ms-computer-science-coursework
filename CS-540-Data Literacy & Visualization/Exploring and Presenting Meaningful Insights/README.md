# Population and Unemployment Analysis

A notebook-based academic analysis of public population and unemployment datasets, intended to demonstrate the preparation and communication of information for different stakeholders.

## Approach

The notebook identifies USDA Economic Research Service sources, loads CSV files, inspects missing values, duplicates and geographic identifiers, and proceeds to preprocessing and visualization. Data quality checks are important when joining independently published datasets.

[Analysis notebook](Module_Nine_Project.ipynb) · [Written project](9-1%20Project_%20From%20Data%20to%20Decisions_%20Exploring%20and%20Presenting%20Meaningful%20Insights.docx)

## Reproduction

Use a Python environment with Jupyter, NumPy, pandas, Matplotlib and seaborn. Obtain the source files from the [USDA county-level datasets](https://www.ers.usda.gov/data-products/county-level-data-sets/) and place the expected versions at `data/PopulationEstimates.csv` and `data/Unemployment2023.csv`, relative to the notebook. Those inputs and the referenced `requirements.txt` were not found in the repository inventory. Install dependencies separately before executing the notebook; skip its requirements-file installation cell if the file is unavailable.

```sh
python -m pip install jupyter numpy pandas matplotlib seaborn
jupyter notebook Module_Nine_Project.ipynb
```

## Limitations

The notebook was inspected but not rerun. No numerical findings or reproducibility claims are made here. Future work should pin dependencies, document source file versions and export representative charts from a verified execution.
