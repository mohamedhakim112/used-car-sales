# Used car sales

**Which body types command the highest prices?**

Convertibles averaged $8,650 across 162 sales. Hatchbacks sold more often, with 679 sales at an average of $6,026.

![Mean sale price by body type](preview.svg)

[Notebook](analysis.ipynb) · [Grouped data](data.csv) · [Presentation](presentation.pptx)

## Data and interpretation

Only 2,166 of 10,000 vehicles were marked Sold. The remaining inventory is excluded from the price calculation. The public table contains 10 groups by Car Type, Gearbox. It excludes personal identifiers and individual profiles.

## Run the analysis

From the project folder, install the dependencies and open the notebook.

```bash
python -m pip install -r requirements.txt
jupyter lab analysis.ipynb
```
