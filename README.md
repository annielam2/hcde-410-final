# hcde-410-final

Term project for HCDE 410 (University of Washington): does neighborhood income relate to outcomes for dogs and cats at Austin Animal Center? The study joins City of Austin shelter intake and outcome records to U.S. Census median household income by ZIP Code Tabulation Area (ZCTA), and tests whether income is associated with euthanasia or length of stay, separately for owner-surrendered and stray/found animals.

This matters because if animals from lower-income neighborhoods fared worse once in the shelter, it would point to an inequity in a public service and show where resources such as low-cost veterinary care or surrender prevention could help.

**Main result:** after controlling for species, pit-bull-type breed, and age, neither euthanasia nor length of stay was associated with ZCTA income in either subset (May 2025 to November 2026).

The full report, code, and analysis are in `A7.ipynb`. This notebook was developed as `A4.ipynb` (proposal, A4) and extended for the study plan (A5) before being renamed for the final report; see the repository's commit history.

## How to run

1. Clone this repository.
2. Create a `data/` folder at the repository root.
3. Download the files below and save them in `data/` under the names shown. `Historical_Intakes.csv` is needed only for Step 6.
4. Install the Python packages: `pip install pandas numpy matplotlib statsmodels openpyxl`
5. Open `A7.ipynb` and run all cells from top to bottom (Kernel → Restart Kernel and Run All Cells).

## Data

The data files are **not included** in this repository. I could not confirm that the City of Austin's open data terms permit redistributing the files, so `data/` is excluded with `.gitignore`. All sources are free to download.

| Save as | Source | Downloaded | Terms | How to download |
|---|---|---|---|---|
| `data/Austin_Animal_Center_Intakes.csv` | City of Austin Open Data: https://data.austintexas.gov/d/pyqf-r2dc | Nov 7, 2026 | City of Austin Open Data Terms of Use | Export → CSV |
| `data/Austin_Animal_Center_Outcomes.csv` | City of Austin Open Data: https://data.austintexas.gov/d/gsvs-ypi7 | Nov 7, 2026 | City of Austin Open Data Terms of Use | Export → CSV |
| `data/Historical_Intakes.csv` | City of Austin Open Data (2013 to 2025 archive): https://data.austintexas.gov/d/wter-evkm | Nov 12, 2026 | City of Austin Open Data Terms of Use | Export → CSV (used only for the feasibility check in Step 6) |
| `data/acs_b19013_zcta_2024.csv` | U.S. Census Bureau, ACS 5-year 2020 to 2024, table B19013, all ZCTAs: https://data.census.gov | Dec 1, 2026 | Public domain (U.S. government work) | Search "B19013", set geography to all ZCTAs in the United States, Download Table → CSV, then rename the `...B19013-Data.csv` file |
| `data/zip_zcta_crosswalk_2025.xlsx` | HRSA GeoCare Navigator (formerly UDS Mapper): https://data.hrsa.gov/GeoCareNavigator/Resources | Dec 1, 2026 | Public domain (U.S. government work) | Download "2025 ZIP Code to ZCTA Crosswalk" (XLSX) |

The shelter files are updated regularly, so a newer download will include more recent records and may produce slightly different numbers than those reported in the notebook.

## License

Code and writing in this repository are released under the MIT License (see `LICENSE`). The data belongs to its publishers: the City of Austin data is subject to the City of Austin Open Data Terms of Use, and the Census Bureau and HRSA data are U.S. government works in the public domain.

## AI use

AI assistance (Claude, Anthropic) was used for code, debugging, and drafting, as described in the AI Use section at the end of the notebook.