# BPC Ingredient Import Analytics

An exploratory data analysis (EDA) portfolio case study for India's beauty and personal-care (BPC) ingredients market. It demonstrates the kind of analysis I do in my Data Analyst role while using synthetic data to protect employer confidentiality.

> **Confidentiality note:** The observations and metrics in this repository are synthetic—not employer data, actual company results, or verified market estimates. Ingredient and manufacturer names are illustrative and do not imply real sourcing, customer, or supplier relationships. This is an independent portfolio demonstration, not an official employer publication.

## Business question

How do modeled annual demand, landed cost, margin potential, and supplier origin vary across the listed cosmetic ingredients, and which records might merit further sourcing review?

## Dataset

The project combines two CSV files in `Data/`. Each contains 12 synthetic ingredient records and 12 fields, including:

- Ingredient, function, manufacturer, and origin country
- Estimated CIF price and landed cost per kg
- Estimated annual India demand and margin potential
- Target formulation, B2B buyer segment, and customer hubs

The second file uses different column labels; the analysis standardizes them before combining. A possible duplicate/product-identity match exists for the two Zinc PCA records (`ING-111` and `ING-206`). They are retained as separate records until a domain expert verifies whether they represent the same grade or product.

## EDA snapshot

These figures describe only the supplied synthetic rows:

- **24** records and **374,200 kg** of combined modeled annual demand.
- Margin potential ranges from **24% to 52%**. The highest listed values belong to Copper Tripeptide-1 (52%) and Ectoin (50%).

### Demand concentration

The five highest-demand ingredients contribute about **61.2%** of the sample total. Glycolic acid (85,000 kg) and niacinamide (65,000 kg) lead.

![Horizontal bar chart of the ten ingredients with the highest modeled annual India demand](reports/figures/top_ingredient_demand.png)

*Snapshot: Top 10 ingredients by modeled annual India demand.*

### Supplier-origin mix

**Germany** has the largest sum of modeled demand by origin country in this sample (122,750 kg across four records).

![Horizontal bar chart of modeled annual ingredient demand grouped by supplier origin country](reports/figures/demand_by_origin.png)

*Snapshot: Modeled demand grouped by supplier origin.*

### Landed cost and demand

Demand and landed cost have a sample Pearson correlation of about **-0.50**. This is descriptive only; it does not establish a market relationship or causation.

![Scatter plot of modeled annual demand versus landed cost, colored by margin potential](reports/figures/demand_vs_cost.png)

*Snapshot: Each point is one synthetic ingredient record; color represents listed margin potential.*

## Run the analysis

Use Python 3.10 or later and install the requirements:

```bash
python -m pip install -r requirements.txt
```

Open [eda_analysis.ipynb](eda_analysis.ipynb) in VS Code with the Jupyter extension, select a Python kernel with the installed requirements, and run all cells from the project root. The notebook recreates the snapshot charts in `reports/figures/`.

## Repository layout

```text
Data/       Synthetic source CSV files
eda_analysis.ipynb  Interactive EDA with explanations, tables, and charts
reports/    Generated figures (created by eda_analysis.ipynb)
```

## Interpretation and limitations

- The workflow is a portfolio demonstration, not a reconstruction of actual employer findings. Dataset values are synthetic and do not represent actual market conditions.
- This is a small, single-snapshot sample with estimated values; demand, costs, and margins have no documented dates, methodology, or confidence intervals.
- Ingredient grades, manufacturers, and product identities may not be comparable. Potential duplicate records require manual review before aggregation or procurement decisions.
- Correlations and rankings are exploratory and should not be used as forecasts or sourcing recommendations without validated data.

## Skills demonstrated

Data quality checks, schema harmonization, descriptive statistics, category aggregation, exploratory visualization, and communicating caveats alongside business insights.
