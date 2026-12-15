
# Online Retail Data Cleaning Project

## Table of Contents

1. [About this project](#about-this-project)
2. [Project objectives](#project-objectives)
3. [Dataset overview](#dataset-overview)
4. [Workbook structure](#workbook-structure)
5. [Data cleaning process](#data-cleaning-process)
   - [Preserving the raw data](#1-preserving-the-raw-data)
   - [Description standardisation](#2-description-standardisation)
   - [Excel Copilot](#3-excel-copilot)
   - [Country standardisation](#4-country-standardisation)
   - [Quantity cleaning](#5-quantity-cleaning)
   - [UnitPrice cleaning](#6-unitprice-cleaning)
   - [Identifier standardisation](#7-identifier-standardisation)
   - [Duplicate investigation](#8-duplicate-investigation)
6. [Results from the saved workbook](#results-from-the-saved-workbook)
7. [Outstanding validation findings](#outstanding-validation-findings)
8. [Tools used](#tools-used)
9. [Project phases](#project-phases)
   - [Phase 1: Excel Data Cleaning](#phase-1-excel-data-cleaning)
   - [Phase 2: Python Data Cleaning](#phase-2-python-data-cleaning)
10. [Power Query Automation and Reusability](#power-query-automation-and-reusability)
11. [What I learned](#what-i-learned)
12. [Source acknowledgement](#source-acknowledgement)


## About this project

This project focuses on cleaning a deliberately messy version of the UCI Online Retail dataset using Microsoft Excel. The training workbook was prepared using Python's OpenPyXL library. It was intentionally made difficult to provide hands-on experience with the kinds of data-quality problems that can occur in real datasets.

Some issues came from the source data, while additional controlled issues were introduced for this exercise. The aim was to investigate the problems, understand the data, make informed decisions and preserve the original records rather than simply applying automatic replacements.

This is the first phase of a larger project. The same dataset will also be cleaned using Python and Pandas. Both approaches will be documented in this repository.

## Project objectives

- Work with a deliberately challenging dataset.
- Preserve the original raw data.
- Clean and standardise data using Excel and Power Query.
- Investigate missing values, inconsistent text, incorrect data types and duplicate records.
- Understand unusual values before deciding whether to change them.
- Validate the results and document the cleaning decisions.
- Explore how AI-assisted features such as Excel Copilot can support data cleaning.

## Dataset overview

The `Online_Retail_Data_Cleaning_Final.xlsx` workbook contains approximately 50,500 rows in the original raw-data sheet and eight columns.

### Dataset files

The repository includes the following CSV files:

| File | Description | Rows | Columns |
|---|---|---:|---:|
| `Raw_Dirty_Data.csv` | Original, deliberately messy training dataset | 50,500 | 8 |
| `Final_Cleaned_data.csv` | Cleaned working dataset after the Excel and Power Query cleaning process | 49,953 | 8 |

The repository also includes `Online_Retail_Power_Query_M_Code.txt`, which contains the M code used for the five Power Query queries created during the cleaning process and the `Power_Query_cleaning _handbook.pdf`, which explains the queries and the cleaning decisions step by step.

| Column | Description |
|---|---|
| InvoiceNo | Invoice or transaction identifier |
| StockCode | Product identifier |
| Description | Product description |
| Quantity | Number of units in a transaction |
| InvoiceDate_Clean | Transaction date and time |
| UnitPrice | Price per unit |
| CustomerID | Customer identifier |
| Country | Customer's country |

The training workbook is derived from the UCI Online Retail dataset. Additional controlled data-quality issues were introduced to make the cleaning exercise more challenging. These additional issues should not be confused with problems in the original UCI dataset.

## Workbook structure

The Excel workbook contains four worksheets:

- **Raw_Dirty_Data:** The original training data, preserved as a reference.
- **Final_Cleaned_data:** The cleaned working dataset.
- **START_HERE:** Information about the training workbook and instructions.
- **Data_Dictionary:** Descriptions of the columns and their cleaning considerations.

The workbook also contains Power Query connections used during the cleaning process.

## Data cleaning process

The cleaning process involved both normal Excel worksheet tools and Power Query. Different methods were used depending on the type of problem being investigated.

### 1. Preserving the raw data

The original raw dataset was retained separately. Cleaning was performed on a separate working output so that the original records remained available for comparison and validation.

### 2. Description standardisation

The Description column was investigated for missing values, inconsistent wording, extra spaces and different descriptions associated with the same StockCode.

A frequency-based lookup was used to identify the most common description for each StockCode. The lookup was merged back into the full dataset using a Left Outer join to preserve the original transaction records.

Question-mark descriptions were also investigated manually. The affected StockCodes were identified, and their other records were checked to establish whether a reliable description could be recovered. Corrections were made where supporting records provided sufficient evidence.

### 3. Excel Copilot

Excel's Clean Data with Copilot feature was used to identify possible inconsistencies in the Description column.

For example, Copilot identified variations between:

- Charlotte Bag Dolly Girl Design
- Charlotte Bag Dollygirl Design

It suggested a consistent version of the description. The suggestion was reviewed before being applied.

This demonstrated how AI-assisted features can help identify possible data-quality problems, while human review remains important because suggestions may not always be correct.

### 4. Country standardisation

A separate country-correction lookup was created to map inconsistent country labels to standard names.

The reviewed mapping was merged back into the main dataset. Country values were changed only where there was sufficient evidence to support the correction.

### 5. Quantity cleaning

Quantity was investigated for missing values, text entries and numeric conversion issues.

Text values such as "six" were converted to their numeric equivalent. Negative quantities were retained because they may represent returns, cancellations or adjustments.

Missing quantities were not automatically replaced with zero.

### 6. UnitPrice cleaning

UnitPrice was investigated for currency symbols, text entries and numeric conversion issues.

Non-numeric characters were handled before converting the values to numbers. Genuine zero prices were retained rather than automatically treated as missing.

### 7. Identifier standardisation

InvoiceNo and StockCode were treated as identifiers rather than numerical measurements.

Both columns were converted to text to preserve numeric-looking and alphanumeric codes.

### 8. Duplicate investigation

Duplicate records were investigated using the full transaction fields rather than individual identifiers.

Repeated InvoiceNo or StockCode values do not automatically indicate duplicate transactions because an invoice can contain several products and a product can appear in many transactions.

## Results from the saved workbook

The following figures were obtained by inspecting the completed Excel workbook.

| Measure | Result |
|---|---:|
| Original raw-data rows | 50,500 |
| Final cleaned-data rows | 49,953 |
| Number of columns | 8 |
| Missing Description values | 36 |
| Missing Quantity values | 684 |
| Missing InvoiceDate_Clean values | 590 |
| Missing UnitPrice values | 703 |
| Missing CustomerID values | 13,481 |
| Negative Quantity values | 983 |
| Zero UnitPrice values | 225 |
| Exact duplicate rows detected in final output | 3 |

Missing values were not automatically filled with invented information. Negative quantities and zero prices were also retained because they require business context before any decision is made.

## Outstanding validation findings

A later inspection of the saved workbook identified 16 transaction dates in InvoiceDate_Clean that fall before December 2010, even though the original transaction period begins in December 2010.

These dates appear to have been affected by a day/month interpretation issue. They were identified but deliberately left unchanged rather than applying an unverified bulk correction to the completed workbook.

The inspection also identified three exact duplicate pairs remaining in the saved final dataset. These are disclosed as outstanding findings rather than being presented as resolved.

Some missing values also remain in the final dataset. They have not all been replaced because missing values can have different meanings and should not be filled without supporting evidence.

The final output is therefore presented as a cleaned working dataset with documented outstanding validation findings, rather than a dataset claimed to be completely error-free.

## Tools used

- Microsoft Excel
- Power Query
- Excel Copilot
- Python OpenPyXL (used to prepare the deliberately messy training workbook)

## Project phases

### Phase 1: Excel Data Cleaning

**Completed.**

This phase involved investigating and cleaning the deliberately messy dataset using Excel worksheet tools, Power Query and Excel Copilot.

### Phase 2: Python Data Cleaning

**Planned.**

The same dataset will be cleaned using Python and Pandas. The Python notebook and its documentation will be added to this repository when completed.

The two approaches will then be compared to highlight their methods, results and practical differences.

## Power Query Automation and Reusability

I also explored how to make the cleaning process reusable with Power Query. Instead of repeating the same steps every time I work with a new dataset, I organised the queries around a main source query called `Raw_Data_Source`, which supplies data to the other dependent queries.

The source query reads from an Excel table named `Table2`. When I have a new dataset with the same structure, I can replace the existing data in `Table2` and click **Data → Refresh All**. Power Query then runs the saved cleaning steps again and updates the cleaned output.

If the new dataset is stored in a table with a different name, I only need to update the source reference in `Raw_Data_Source`. The other dependent queries can remain unchanged.

This helped me understand how to turn a one-time data-cleaning exercise into a process that I can reuse with new datasets.


## What I learned

This exercise reinforced that data cleaning involves much more than removing blanks, changing formats or deleting repeated rows.

It requires understanding what each column represents, investigating unusual values, checking records against one another and deciding whether a correction is supported by evidence.

Working with a deliberately difficult dataset provided an opportunity to practise these decisions using Excel, Power Query and AI-assisted features. It also reinforced the importance of preserving raw data, validating transformations and documenting unresolved issues.

## Source acknowledgement

The underlying retail transaction data is derived from the **UCI Online Retail dataset**.

The custom training workbook contains additional controlled data-quality issues introduced specifically for this learning exercise. The original UCI dataset should be acknowledged and its terms followed when sharing the data.
