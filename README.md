# data-analysis-with-excel

A designed 15-sessions data analysis with excel for economics and commerce for beginners, Targeting to help them build a Junior Data Analyst basic prerequisites core concept and workflows to be able to tackle some business problem.

</br>

## Session 01: Thinking Like a Junior Data Analyst & Excel Foundations

* **Domain**: Commerce (Regional Retail Operations)

* **Learning Objectives**:
    * Explain the responsibilities and end-to-end workflow of a junior data analyst.
    * Translate a vague business complaint into specific, measurable analytical questions.
    * Navigate Excel workbooks, worksheets, rows, columns, and structured ranges safely (separating raw data from working tabs).
    * Compute baseline summary metrics and interpret them in a commercial context.

* **Main Professional Scenario**: You join a multi-branch retail chain experiencing uneven revenue and operating costs across its stores. Your supervisor provides a 24-branch performance log and asks for an initial baseline diagnostic.

* **Excel Concepts & Functions**: Workbook/worksheet hygiene (Raw vs. Working tabs), cell formatting, basic arithmetic formulas, `MIN`, `MAX`, `AVERAGE`, `MEDIAN`, `COUNT`, `COUNTA`.

* **Analytical Techniques**: Problem-to-question translation, data vs. information distinction, baseline descriptive summary.

* **Practical Tasks ( dataset ≥ 20 rows)**: Inspect the 24-branch dataset, preserve raw data, build a baseline KPI summary block, identify top/bottom branches, and distinguish observation from interpretation.

* **Homework Objectives ( dataset ≥ 20 rows)**: Evaluate a 25-record store-level staff and sales log, flag incomplete entries, compute summary metrics, and write a brief analytical memo.

* **Expected Deliverables**: Cleanly organized Excel workbook (`Raw_Data` + `Baseline_Analysis` tabs) + written analytical questions and initial findings.

* **Connection to Next Session**: Moves from single-table summary formulas to inspecting data types, multi-column records, sorting, and filtering in an economics dataset.

</br>

## Session 02: Datasets, Data Types, Sorting & Filtering in Economic Analysis

**Domain**: Economics (Consumer Price Index & District Commodity Prices)

* **Learning Objectives**:
    * Distinguish observations, variables, dimensions, and Excel data types (numeric, currency/index, date, text/categorical).
    * Apply multi-level sorting and filtering without corrupting row integrity.
    * Identify surface anomalies and price patterns across regions and commodity groups.

* **Main Professional Scenario**: You assist an economic policy research unit tracking monthly retail prices and Consumer Price Index (CPI) baskets across 30 district-commodity records.

* **Excel Concepts & Functions**: Data types, number & date formatting, Multi-Level Sort, AutoFilter, `SUBTOTAL` (for filtered views).

* **Analytical Techniques**: Dataset profiling, structural auditing, exploratory slicing.

* **Practical Tasks ( dataset ≥ 20 rows):** Audit column types on a 30-row regional price table, filter essential food vs. non-food items, sort highest month-over-month price jumps, and flag suspicious formatting errors.

* **Homework Objectives ( dataset ≥ 20 rows):** Slice and sort a 28-row urban vs. rural household cost-of-living dataset to answer targeted inflation questions.

* **Expected Deliverables**: Filtered/sorted analytical sheets + short Data Dictionary & Initial Observations note.

* **Connection to Next Session**: Directly addresses the broken dates, extra spaces, and text-stored numbers uncovered during data profiling.

</br>

## Session 03: Cleaning Messy Text, Dates & Formatting Inconsistencies

**Domain**: Commerce (E-Commerce & Wholesale Customer Order Records)

* **Learning Objectives**:
    * Diagnose hidden whitespace, inconsistent capitalization, concatenated codes, and text-formatted numbers/dates.
    * Apply text and date functions non-destructively using helper columns and `Paste Values`.
    * Maintain an auditable cleaning log explaining every transformation made.

* **Main Professional Scenario**: A wholesale distributor's CRM/order export (32 order records) fails to group customer cities or sort order dates properly due to messy manual entry.

* **Excel Concepts & Functions**: `TRIM`, `CLEAN`, `UPPER`, `LOWER`, `PROPER`, `LEFT`, `RIGHT`, `MID`, `LEN`, `FIND/SEARCH`, `DATEVALUE`, `VALUE`, Text-to-Columns, Paste Values.

* **Analytical Techniques**: Data cleaning and preprocessing, data hygiene documentation.

* **Practical Tasks ( dataset ≥ 20 rows)**: Standardize city names, parse region/product codes from SKU strings, convert text dates/amounts into valid Excel dates and numbers, and log changes.

* **Homework Objectives ( dataset ≥ 20 rows)**: Clean a 30-row supplier invoice and delivery export while preserving an untouched raw tab.

* **Expected Deliverables**: Cleaned order dataset + structured Data Cleaning Log.

* **Connection to Next Session**: Builds on clean formatting to tackle missing values, duplicate records, validation rules, and visual anomaly alerts.