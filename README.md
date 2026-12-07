# Energy Burden and Rooftop Solar Across California Counties

Katelyn Vu 
UW MSDS Class of 2027

## Abstract

This project examines the relationship between household energy burden and residential solar adoption across California's 58 counties. Using data from the U.S. Department of Energy's Low-Income Energy Affordability Data (LEAD) Tool and California Distributed Generation Statistics (DGStats), I investigate whether counties with higher energy burdens have fewer residential solar installations and how housing characteristics, particularly renter share and detached-home share, relate to energy burden and solar adoption.

The analysis combines household energy estimates, housing characteristics, and residential solar installation records at the county level. Solar adoption is measured as the number of residential solar installations per 1,000 households to account for differences in county population size.

The findings show no statistically significant monotonic relationship between county-level energy burden and solar adoption. However, counties in the middle energy-burden group have the highest median solar density. Housing characteristics show stronger associations with energy burden: counties with higher renter shares tend to have lower energy burdens, while counties with larger shares of detached homes tend to have higher energy burdens. Neither housing measure has a statistically significant relationship with overall solar density.

These findings suggest that energy burden alone does not explain the distribution of residential solar adoption across California. Housing composition, income, homeownership, and utility data coverage may also contribute to differences in solar adoption.

## Research Questions

This project addresses two main research questions:

1. **Do counties with the highest energy burden have the fewest solar installations?**
   - Examine the relationship between county-level household energy burden and residential solar installations per 1,000 households.
   - Compare solar adoption across low-, medium-, and high-energy-burden counties.
   - Evaluate whether solar installations are distributed proportionally to the number of households across burden groups.

2. **How do renter share and housing type relate to energy burden and solar adoption?**
   - Examine the relationship between renter-occupied household share and energy burden.
   - Investigate whether the share of detached homes is associated with energy burden.
   - Explore whether housing composition is related to residential solar adoption.

## Reproducibility

This project was developed using Python and Jupyter Notebook. The analysis is documented in a reproducible notebook that includes data ingestion, cleaning, transformation, aggregation, statistical analysis, and visualization.

To reproduce the analysis, clone this repository:

```bash
git clone https://github.com/kkatevu/Data_512_final.git
cd https://github.com/kkatevu/Data_512_final.git
```

Install the required dependencies:

```bash
pip install pandas numpy matplotlib seaborn scipy geopandas jupyter
```

Open the main analysis notebook and run the cells in order. The notebook contains Markdown explanations alongside the code to document the analytical process, data transformations, and findings.

### Repository Contents

The repository is organized to include:

- **Main analysis notebook:** Contains the research questions, methodology, statistical analysis, visualizations, findings, and discussion.
- **Data cleaning notebook:** Documents the ingestion, cleaning, filtering, and aggregation of the original datasets.
- **Figures:** Contains exported figures and maps generated throughout the project.
- **README:** Provides project background, data sources, setup instructions, and reproducibility information.

## Data Sources and Licensing

This project combines two primary datasets to examine the relationship between household energy affordability and residential solar adoption.

### Dataset 1: Low-Income Energy Affordability Data (LEAD) Tool, 2022 Update

- **Source:** U.S. Department of Energy (DOE)
- **Link:** https://data.openei.org/submissions/6219
- **Description:** Provides modeled estimates of household energy characteristics, including income, energy expenditures, fuel type, housing type, and geography. Each row represents a modeled group of households rather than an individual household.
- **License:** Creative Commons Attribution 4.0 International (CC BY 4.0).

LEAD is used to calculate county-level household energy burden and aggregate housing characteristics. Energy burden represents the percentage of household income spent on household energy costs.

### Dataset 2: California Distributed Generation Statistics (DGStats)

- **Source:** California Distributed Generation Statistics
- **Link:** https://www.californiadgstats.ca.gov/downloads/
- **Description:** Provides records of distributed generation projects interconnected under participating investor-owned utilities' tariffs, including net energy metering systems.
- **Coverage:** This project uses current and historical records from Pacific Gas and Electric (PG&E), Southern California Edison (SCE), and San Diego Gas & Electric (SDG&E).
- **Terms of Use:** https://www.californiadgstats.ca.gov/terms_of_use/

DGStats is used to calculate cumulative residential photovoltaic installation counts by county. The installation counts are normalized by household population to calculate solar installations per 1,000 households.

## If you would like to run data_cleaning.ipynb, download the following data

Use the links below to download the data needed for analysis. Add the data into a folder called raw_data in your cloned repository. The folder should include:

**Folder 1: "Interconnected_data"**

1. raw_data/Interconnected_data/PGE_Interconnected_Project_Sites_Historical-Jan2020.csv
2. raw_data/Interconnected_data/PGE_Interconnected_Project_Sites_Jan2020-Sep2026.csv
3. raw_data/Interconnected_data/SCE_Interconnected_Project_Sites_Historical-Jan2020.csv
4. raw_data/Interconnected_data/SCE_Interconnected_Project_Sites_Jan2020-Sep2026.csv
5. raw_data/Interconnected_data/SDGE_Interconnected_Project_Sites_Historical-Sep2026.csv

**Folder 2: "LEAD_data"**

1. raw_data/LEAD_data/CA AMI Census Tracts 2022.csv
2. raw_data/LEAD_data/CA AMI Counties 2022.csv
3. raw_data/LEAD_data/CA FPL Census Tracts 2022.csv
4. raw_data/LEAD_data/CA FPL Counties 2022.csv
5. raw_data/LEAD_data/CA LLSI Census Tracts 2022.csv
6. raw_data/LEAD_data/CA LLSI Counties 2022.csv
7. raw_data/LEAD_data/CA SMI Census Tracts 2022.csv
8. raw_data/LEAD_data/CA SMI Counties 2022.csv

**Data limitation:** DGStats does not necessarily capture every residential solar installation in California. In particular, installations associated with municipal utilities and other providers may be missing. Counties with zero or unusually low installation counts should therefore not automatically be interpreted as having no residential solar adoption.

## Methodology

The analysis follows several main steps:

1. **Data ingestion:** Load the LEAD household estimates and current and historical DGStats installation records.
2. **Data cleaning:** Filter DGStats records to residential photovoltaic installations and standardize county names and identifiers. Clean LEAD records and calculate household-weighted energy burden measures.
3. **County aggregation:** Aggregate household estimates and solar installation counts to the county level, then combine the datasets using county identifiers.
4. **Feature engineering:** Calculate solar installations per 1,000 households and summarize housing characteristics, including renter share and detached-home share.
5. **Statistical analysis:** Use Spearman rank correlations to examine associations between energy burden, housing characteristics, and solar adoption. Use Kruskal-Wallis tests to compare solar density distributions across energy-burden groups.
6. **Visualization:** Create county-level visualizations and distribution comparisons to communicate patterns in energy burden, housing characteristics, and solar adoption.

## Limitations

Several limitations should be considered when interpreting the findings:

- **Geographic aggregation:** The analysis is conducted at the county level. County-level associations do not necessarily represent relationships among individual households.
- **Modeled household estimates:** LEAD provides estimates for groups of households rather than individual household observations.
- **Solar data coverage:** DGStats primarily represents participating investor-owned utilities and may not include all residential solar installations across California.
- **Temporal alignment:** LEAD household estimates represent 2022, while DGStats contains installation records spanning multiple years. The primary solar adoption measure uses cumulative installations through 2022.
- **Income and energy burden:** Energy burden is calculated relative to household income, so income is mechanically related to the measure and should be considered when interpreting results.

## Ethical considerations:
LEAD values are modeled, and rounded to whole percentages because ACS is based on a
small sample. I will not make claims about individual households. In addition, LEAD cannot
extrapolate energy burden by race or demographics, so I will not make race-based claims. Also,
DGStats covers only the three large investor-owned utilities (PG&E, SCE, and SDG&E), so
areas served by municipal utilities may be missing. I will not treat missing areas as having no
solar.

## Unknowns and Dependencies:
LEAD is by census tract and DGStats is by ZIP code. To keep this simple, I
compare at the county level, which depends on a county field in both datasets or a crosswalk file.
This is my biggest risk. 

## Relevant Links

- [U.S. Department of Energy — LEAD Tool](https://www.energy.gov/cmei/scep/low-income-energy-affordability-data-lead-tool)
- [LEAD Dataset — OpenEI](https://data.openei.org/submissions/6219)
- [California DGStats Downloads](https://www.californiadgstats.ca.gov/downloads/)
- [DGStats Terms of Use](https://www.californiadgstats.ca.gov/terms_of_use/)
- [Python Documentation](https://docs.python.org/3/)
- [Pandas Documentation](https://pandas.pydata.org/docs/)
- [SciPy Documentation](https://docs.scipy.org/doc/scipy/)
- [Matplotlib Documentation](https://matplotlib.org/stable/)

## Acknowledgments

This project was completed as part of the final project for the Master of Science in Data Science program at the University of Washington, Seattle.


