# Air Quality & Household Income Across U.S. Counties (2022)

**Do higher-income U.S. counties breathe cleaner air?** This project merges EPA air quality data with U.S. Census income data for 587 counties to test the hypothesis that lower-income counties have worse air.

**Tools:** Python, pandas, matplotlib, Jupyter / Google Colab
**Author:** Dhanvi Doshi, MS in Public Policy (NYU Wagner) · Spring 2026

![Average median AQI by income group](figures/aqi_by_income_group.png)

## Key findings

- **587 counties** had both 2022 air quality and median household income data after cleaning and merging.
- Average median AQI barely changes across low, medium and high income groups (about 42 to 43 in every group).
- A scatter plot of income against AQI shows no clear pattern, and some of the lowest-income counties (such as Apache County, Arizona) have some of the cleanest air.
- The correlation between median household income and median AQI is about **-0.03**, so income explains less than 1% of the variation in county air quality.
- **Income alone is a weak predictor of air quality.** Geography (for example wildfire smoke and dry Western climates), industrial activity and local or state policy are likelier drivers.

| Income group (thirds) | Counties | Income range | Avg. median AQI |
|---|---|---|---|
| Low | 196 | $37,663 to $64,582 | 42.0 |
| Medium | 195 | $64,601 to $79,901 | 43.0 |
| High | 196 | $79,909 to $167,531 | 42.0 |

*AQI = Air Quality Index. Lower is cleaner; 0 to 50 is "Good."*

## Data sources

| Dataset | Source | File |
|---|---|---|
| Annual AQI by County, 2022 | U.S. EPA, [Pre-Generated Data Files](https://aqs.epa.gov/aqsweb/airdata/download_files.html) | `data/annual_aqi_by_county_2022.csv` |
| Median Household Income (Table B19013), American Community Survey 2022 1-Year Estimates | U.S. Census Bureau, [data.census.gov](https://data.census.gov/table/ACSDT1Y2022.B19013) | `data/ACSDT1Y2022.B19013-Data.csv` |

## Method

1. **Load** both CSVs with pandas.
2. **Clean the income data:** drop the Census metadata row, keep county name and income, convert income to numbers, and remove words like "County", "Parish" and "Borough" so names match the EPA file ("Baldwin County, Alabama" becomes "Baldwin, Alabama").
3. **Clean the AQI data:** keep state, county and median AQI, and format names the same way ("Baldwin, Alabama").
4. **Merge** the two datasets on county name, leaving 587 counties.
5. **Analyze:** a scatter plot of income vs. AQI, a look at the 10 lowest-income counties, and a bar chart comparing average AQI across three equal-sized income groups.

![Income vs. AQI scatter plot](figures/income_vs_aqi_scatter.png)

## Limitations

- The ACS 1-year survey only covers counties with 65,000+ residents, and EPA data only covers counties with air monitors, so rural counties are underrepresented.
- This is a descriptive comparison, not a causal analysis, and it does not control for region, industry or policy.

## How to run it

**Google Colab (no install):** open `income_air_quality_analysis.ipynb` in [Google Colab](https://colab.research.google.com) (File > Upload notebook). In Colab's file panel, create a `data` folder, upload the two CSVs into it, then choose **Runtime > Run all**.

**On your own computer:**
```bash
pip install -r requirements.txt
jupyter notebook income_air_quality_analysis.ipynb
```

## Repository layout

```
├── README.md
├── income_air_quality_analysis.ipynb   # the full analysis
├── requirements.txt                    # Python packages needed
├── data/                               # raw EPA and Census CSVs
└── figures/                            # charts produced by the notebook
```

## Next step

A follow-up project will test the likelier drivers named above by adding Census region, urban/rural status, EPA Toxics Release Inventory (industrial emissions) and a state policy variable, then running a multiple regression.
