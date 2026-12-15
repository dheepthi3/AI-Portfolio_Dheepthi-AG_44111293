# Prompts Used

This file documents the prompts used with an AI assistant while building the **Messy Data Cleaning Assistant**. Each section lists the prompt, what it produced, and what I reviewed or changed myself.

**AI tool used:** Claude (Anthropic)
**Project stack:** Python, Streamlit, Pandas, ReportLab

---

## 1. Sample Dataset Generation

**Prompt:**
> Write a Python script that generates a messy contacts dataset of about 120 records with the columns record_id, full_name, phone, email, city, signup_date. Include missing values, duplicate records, invalid emails, inconsistent phone formats, different city spellings and inconsistent date formats. Save it as a CSV file in a data folder.

**What it produced:** The base of `generate_data.py`, which creates `data/messy_contacts.csv`.
**What I did:** Ran the script, checked the output file, and confirmed it contains duplicates, missing values and mixed formats.

---

## 2. Data Cleaning Functions

**Prompt:**
> Create Pandas functions to clean the contacts data: trim and title-case names, standardise phone numbers to 10 digits, lowercase emails, correct common city misspellings (for example Chenai to Chennai, Bangalore and Bengaluru), and convert all dates to YYYY-MM-DD.

**What it produced:** `clean_name`, `clean_email`, `clean_phone`, `clean_city` and `clean_date` in `app.py`.
**What I did:** Tested each function on rows from the sample dataset and adjusted the rules where results were wrong.

---

## 3. Streamlit Interface

**Prompt:**
> Build a Streamlit app where the user can upload a CSV file or use the sample dataset, view the original data, see a dataset overview (total records, columns, duplicate rows), and clean everything with one button.

**What it produced:** The upload section, dataset overview and "Clean All Automatically" workflow.
**What I did:** Ran the app, tested the upload and sample dataset options, and arranged the sections in a logical order.

---

## 4. Manual Corrections and Duplicate Removal

**Prompt:**
> Add a section that shows suggested corrections in a table with an Approve checkbox for each one, and an Apply Approved Corrections button. Also add buttons to remove duplicate records and reset the dataset to the original.

**What it produced:** The Data Cleaning Suggestions table, Duplicate Removal section and Reset button.
**What I did:** Tested approving a few suggestions and confirmed that only approved changes were applied.

---

## 5. Data Quality Analysis and Before/After Comparison

**Prompt:**
> Add a Before and After comparison showing records, missing values, duplicates, invalid emails, invalid dates, invalid phone numbers and a completeness percentage, so the user can see the effect of cleaning.

**What it produced:** The metrics comparison section and the helper functions `missing_cells`, `completeness_score`, `count_invalid_emails`, `count_invalid_dates` and `count_invalid_phones`.
**What I did:** Compared the numbers with manual counts to confirm they were reasonable.

---

## 6. Smart Data Analysis (Rule-Based)

**Prompt:**
> Add an Analyze My Dataset button that checks the data using predefined Python rules (no external AI API) and shows the main data quality problems with recommendations to fix them.

**What it produced:** The `smart_data_analysis` function and the recommendations section.
**What I did:** Kept it rule-based on purpose so the app works offline without an API key, and noted this in the README.

---

## 7. Audit Log

**Prompt:**
> Add a Generate Cleaning Audit Log button that records each cleaning action (row, column, old value, new value) and lets the user download the log as a
