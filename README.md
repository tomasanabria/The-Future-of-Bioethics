# The Future of Bioethics - International Comparators of Funding

## Running the Code
Before running the scripts, install the required Python packages:
    python -m pip install pandas openpyxl

**All commands should be run from the main repository folder**:
    cd /workspaces/The-Future-of-Bioethics

## Country Selection
Scopus query used for preliminary country selection:

TITLE-ABS-KEY
(
    bioethic* OR "medical ethic*" OR "clinical ethic*" OR "healthcare ethic*" OR "health care ethic*" OR "research ethic*" OR "empirical bioethics" OR neuroethic* OR "public health ethic*" OR "global health ethic*" OR "genomic ethic*" OR "genetic ethic*" OR "biobank* ethic*" OR "biotechnology ethic*" OR "digital health ethic*" OR "AI ethic*" OR "ethics of artificial intelligence"
)
AND
(
    medic* OR biomed* OR clinical OR healthcare OR "health care" OR hospital* OR patient* OR physician* OR doctor* OR provider* OR "public health" OR "global health" OR "clinical trial*" OR "human subject*" OR "research participant*" OR genomics* OR genetic* OR biobank* OR biotech* OR neuroscience OR neurotechnology OR "digital health" OR "health data"
)
OR
TITLE-ABS-KEY 
(
    "informed consent" OR "patient autonomy" OR "shared decision making" OR "ethical decision making" OR "ethics committee*" OR "ethics consultation" OR "ethics consult*" OR "moral distress" OR "ethical dilemma*" OR "ethical challenge*" OR "end-of-life" OR "life-sustaining treatment" OR "withholding treatment" OR "withdrawing treatment" OR "medical futility" OR "resource allocation" OR "triage ethics" OR "medical error disclosure" OR "disclosure of medical error*"
)
AND
(
    medic* OR biomed* OR clinical OR healthcare OR "health care" OR hospital* OR patient* OR physician* OR doctor* OR provider* OR "clinical trial*" OR "human subject*"OR "research participant*"
)

## Secondary Search Strategy
After the country selection, the secondary dataset was constructed using a Scopus Advanced Search to identify publications that explicitly self-identify with bioethics or closely related named ethics subfields. The search focused on terms such as "bioethic*", "medical ethic*", "clinical ethic*", "research ethic*", "public health ethic*", "global health ethic*", and "neuroethic*" in the title, abstract, or keywords.

This search strategy was designed to prioritize precision and reproducibility. It captures a conservative baseline of publications that present themselves as part of bioethics or a closely related ethics subfield, rather than all biomedical publications that mention ethics, consent, or review procedures in passing.

The general Scopus query template was:

TITLE-ABS-KEY(
    bioethic* OR "medical ethic*" OR "clinical ethic*" OR "research ethic*"
    OR "public health ethic*" OR "global health ethic*" OR neuroethic*
)
AND PUBYEAR > [YEAR BEFORE YEAR OF INTEREST]
AND PUBYEAR < [YEAR AFTER YEAR OF INTEREST]
AND (
    LIMIT-TO(AFFILCOUNTRY, "[COUNTRY OF INTEREST]")
)

The year and country parameters were changed for each country-year dataset. The Scopus country filter was used to generate an initial candidate set, but because Scopus includes a publication under a country if any author has an affiliation there, an additional screening step was applied after export.

## Exportation Parameters
After each Scopus search was completed, the search results were exported with the metadata fields required for bibliometric, affiliation, keyword, and funding analysis. These were the following parameters

<p align="center">
  <img src="Other/Exportation Parameters.png" alt="Scopus export parameters" width="600">
</p>

These fields were exported so that the downstream Python workflows could support later bibliometric or keyword-based analyses.

## Initial Screening
The Python code for the initial screening is stored in:

**Scripts/affiliation_screening_script.py**

This script reads **.xlsx files that need to be reexported from the Scopus .csv export files**. It identifies the first and last authors, extracts their institutional affiliation information, and flags whether either author is affiliated with an institution in the country of interest. The output is a compact screening file with five columns: first author, first-author affiliation, last author, last-author affiliation, and the relevant country-specific affiliation indicator, such as Chinese Affiliation, American Affiliation, British Affiliation, or South African Affiliation.

**General command template**: python Scripts/affiliation_screening_script.py --input "Data/[FILE NAME].xlsx" --output "Data/[COUNTRY] - Screened Data - [YEAR].xlsx" --country "[COUNTRY]"

Example for China 2020: python Scripts/affiliation_screening_script.py --input "Data/China - Raw Data - 2020.xlsx" --output "Data/China - Screened Data - 2020.xlsx" --country China

This step was used to create a more focused country-specific dataset before downstream funding analysis.

## Funder Mentions
The Python code for the funder cleaning and normalization workflow is stored in:

**Scripts/funder_cleaning_script.py**

This script takes the screened country-year datasets, filters to retained articles, extracts Scopus funding details, standardizes funder names, removes repeated acronym variants, deduplicates funders within each article, and generates article-level funder counts.

The main output is an Excel file for each country-year dataset. The primary sheet contains three columns: Raw Variants Normalized, Funder, Articles Funded

The script also produces supporting sheets for auditability, including article-level funder transformations, normalization review, summary statistics, and method notes.

**General command template**: python Scripts/funder_cleaning_script.py --input "Data/[FILE NAME].xlsx" --year [YEAR]

Example for 2020: python Scripts/funder_cleaning_script.py --input "Data/Data Set 2020.xlsx" --year 2020

## Funder Categorization
After the funder-cleaning script generated article-level funder counts, each funder was manually reviewed and classified by "Type" and "Country of Origin". Funder type categories included "Government Agency", "Foundation/Charity", "Public International Agency", 
Private International Agency", "Academic Institution", "Hospital System", "Corporation". During this review, funders that appeared to belong to the same parent institution were noted and consolidated when there was sufficient evidence that they referred to the same broader funder.

## Summary Tables
A cleaned funder dataset was then created with four columns: "Funder", "Articles Funded", "Type", and "Country of Origin". This cleaned dataset was used to generate summary tables showing the top five funders, with all remaining funders grouped as Other, as well as funded-publication counts by funder type and country of origin.

These counts represent counts of funder mentions rather than unique publication counts because one article may list multiple funders.

The Python code for the summary table construction workflow is stored in:

**Scripts/summary_tables_script.py**

**General command template**: python Scripts/summary_tables_script.py --input "Data/[CLEAN FUNDER FILE NAME].xlsx" --output "Data/[SUMMARY TABLE OUTPUT FILE NAME].xlsx"

Example for China 2020: python Scripts/summary_tables_script.py --input "Data/China 2020 Clean Funders.xlsx" --output "Data/China 2020 Summary Tables.xlsx"