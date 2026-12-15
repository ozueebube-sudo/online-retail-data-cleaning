# Online Retail Data Cleaning Project

## About this project

This project is about cleaning a deliberately messy version of the UCI Online Retail dataset using Excel. The training workbook was prepared with Python's OpenPyXL library. It was made intentionally difficult so I could practise dealing with the kinds of data-quality problems that can appear in real datasets.

Some issues came from the source data, while additional controlled issues were introduced for this exercise. The aim was not to rush through the data or replace every unusual value. I wanted to investigate each problem, understand what the values meant, make careful decisions and keep the original data available for reference.

This is the Excel phase of a larger project. I plan to clean the same dataset again using Python and Pandas. Both approaches will be documented in this same GitHub repository. The Python work has not been completed yet.

## What I wanted to achieve

- Work with a deliberately challenging dataset rather than a perfectly prepared example.
- Keep an untouched copy of the raw data.
- Use Excel and Power Query to investigate and clean the data.
- Check missing values, inconsistent text, data types, dates and duplicates.
- Avoid changing values unless there was enough evidence to support the change.
- Record the decisions made during cleaning and check the results afterwards.
- Use Excel Copilot to help identify possible inconsistencies, while checking its suggestions myself.

## The dataset

The workbook contains eight fields:

| Column | What it represents |
|---|---|
| `InvoiceNo` | Invoice or transaction number |
| `StockCode` | Product code |
| `Description` | Product description |
| `Quantity` | Number of units on a transaction line |
| `InvoiceDate_Clean` | Transaction date and time in the cleaned output |
| `UnitPrice` | Price per unit |
| `CustomerID` | Customer identifier |
| `Country` | Customer's country |

The training workbook contains approximately 50,500 rows in its raw-data sheet. It is derived from the UCI Online Retail dataset. The additional problems introduced for this exercise belong to this custom training copy; they should not be described as problems introduced by the original UCI dataset.

## What's inside the workbook?

The Excel workbook contains four worksheets:

- **`Raw_Dirty_Data`** keeps the original training data unchanged.
- **`Final_Cleaned_data`** contains the cleaned working output.
- **`START_HERE`** explains the purpose of the training workbook and gives basic instructions.
- **`Data_Dictionary`** describes the columns and points out things to consider when cleaning them.

The workbook also contains Power Query connections used during the work, including queries for the raw data, description standardisation, country corrections and the final cleaned data.

## How I approached the cleaning

I used a combination of normal Excel worksheet tools and Power Query. I chose the method that made sense for each task rather than forcing every step into one tool.

### Keeping the original data safe

I kept the raw worksheet as a reference and worked with a separate cleaned output. This meant I could compare the results with the original records without losing the starting point.

### Investigating descriptions

I checked the Description column for blanks, extra spaces, inconsistent wording and different descriptions attached to the same StockCode.

For supported cases, I used a frequency-based lookup to identify the most common description for a StockCode. I then merged the lookup back into the full transaction data using a Left Outer join, so the original transaction rows were retained.

I also investigated descriptions containing question marks. I filtered those entries, noted the StockCodes involved and checked the other records for each code. When the other records clearly showed the intended description, I used that evidence to correct the questionable entry. I did not make up descriptions where the available records did not provide a reliable answer.

### Using Excel Copilot

I also tried Excel's **Clean Data with Copilot** feature to identify inconsistent text. One suggestion involved these two versions of a description:

- `Charlotte Bag Dolly Girl Design`
- `Charlotte Bag Dollygirl Design`

Copilot suggested using one consistent version. I treated the suggestion as something to review, not something to accept automatically. AI can help point out possible problems, but the data still needs to be checked.

### Standardising country names

I created a separate country-correction lookup, reviewed the country labels and matched confirmed variations to a standard name. I then merged the reviewed mapping back into the main data.

I did not change a country simply because its name looked unusual. Where there was no reliable reason to change a value, I kept it.

### Cleaning Quantity and UnitPrice

I checked both columns for text values, missing values and conversion problems.

- I converted Quantity values to numbers, including handling the text value `six`.
- I cleaned UnitPrice values that contained currency symbols or other non-numeric characters before converting them to numbers.
- I kept missing values missing instead of replacing them with zero.
- I did not automatically treat zero prices as missing.
- I kept negative quantities because they can represent returns, cancellations or adjustments.

### Keeping identifiers as text

InvoiceNo and StockCode identify transactions and products. They are not measurements, so I treated them as text. This also helps preserve codes that contain letters as well as numbers.

### Investigating duplicates

I checked for duplicate transaction rows using the full set of transaction fields. I did not treat a repeated InvoiceNo, StockCode or CustomerID on its own as proof of a duplicate. A single invoice can contain several products, and the same product can appear in many transactions.

## Results from the saved workbook

The figures below come from an inspection of the workbook saved for this project.

| Check | Result |
|---|---:|
| Rows in `Raw_Dirty_Data`, excluding the header | 50,500 |
| Rows in `Final_Cleaned_data`, excluding the header | 49,953 |
| Columns in the final output | 8 |
| Missing Description values | 36 |
| Missing Quantity values | 684 |
| Missing InvoiceDate_Clean values | 590 |
| Missing UnitPrice values | 703 |
| Missing CustomerID values | 13,481 |
| Negative Quantity values | 983 |
| Zero UnitPrice values | 225 |
| Exact duplicate rows still detected in the saved output | 3 |

These figures describe the saved workbook; they do not mean that every remaining issue has been resolved. Missing CustomerIDs, for example, should not be filled with invented identifiers. Negative quantities and zero prices also need to be understood in the context of retail transactions.

## Things identified but left unchanged

During a later check of the saved workbook, I found 16 transaction dates in `InvoiceDate_Clean` that fall before December 2010, even though the original transaction period begins in December 2010. They appear to be affected by a day/month interpretation problem.

I chose not to make another bulk change to the completed workbook because the proposed correction had not been safely verified. The 16 dates are therefore recorded as outstanding validation findings.

The inspection also found three exact duplicate pairs still present in the saved final table. They are disclosed here rather than being described as resolved.

Some missing values also remain in Description, Quantity, InvoiceDate_Clean, UnitPrice and CustomerID. They have not all been replaced because missing values can have different meanings and should not be filled without evidence.

For these reasons, I describe this as a **cleaned working dataset with documented outstanding checks**, rather than claiming that it is completely error-free.

## Tools used

- Microsoft Excel
- Power Query
- Excel Copilot
- Python OpenPyXL, used to prepare the deliberately messy training workbook

The next phase will use Python and Pandas to clean the same dataset. When that work is complete, I will add the notebook and its documentation here and update this README with the Python process and a comparison of the two approaches.

## Planned repository layout

```text
online-retail-data-cleaning/
│
├── README.md
├── Excel/
│   ├── Online_Retail_Data_Cleaning_Final.xlsx
│   ├── Excel_Cleaning_Documentation.pdf
│   └── Excel_Cleaning_Notes.md
│
├── Python/
│   ├── Online_Retail_Cleaning.ipynb
│   └── Python_Cleaning_Notes.md
│
├── data/
└── images/
```

The Python files will be added when that phase is ready. The raw and cleaned datasets will only be included where their size and redistribution terms allow.

## What I took away from this exercise

This project taught me that cleaning data is more than removing blanks, changing formats or deleting repeated rows. It means understanding what each column represents, checking unusual values against other records, deciding what can and cannot be corrected, and validating the result.

Working with a deliberately difficult training dataset gave me the chance to practise those decisions using Excel, Power Query and Copilot. It also reinforced the importance of keeping the raw data and documenting what remains unresolved.

## Source acknowledgement

The underlying retail transaction data is derived from the **UCI Online Retail dataset**. The custom training workbook includes additional controlled issues introduced for this learning exercise. The original UCI dataset should be acknowledged and its terms followed when sharing the data.
