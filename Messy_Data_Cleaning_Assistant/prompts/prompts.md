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
> Add a Generate Cleaning Audit Log button that records each cleaning action (row, column, old value, new value) and lets the user download the log as a CSV file.

**What it produced:** The audit log table and the `data_cleaning_audit_log.csv` download.
**What I did:** Ran a cleaning pass and checked that the logged changes matched the data.

---

## 8. Data Visualisation

**Prompt:**
> Add charts using Streamlit for missing values by column, city-wise record distribution, data quality improvement before and after cleaning, and invalid data comparison.

**What it produced:** The bar charts built with `st.bar_chart`.
**What I did:** Checked that the charts updated after cleaning and that the labels were readable.

---

## 9. PDF Report

**Prompt:**
> Use ReportLab to generate a professional PDF report containing the dataset overview, the cleaning operations performed, and the before and after comparison, with a download button.

**What it produced:** The `create_pdf_report` function and the Download Professional PDF Report button.
**What I did:** Downloaded the PDF, opened it, and checked that the tables and numbers were correct.

---

## 10. Testing, Bug Fixes and Documentation

**Prompt:**
> Review my project for bugs. Check that the cleaning results are correct and tell me if anything is wrong in the date handling.

**What it produced:** Found that year-first dates such as 2025/04/10 were converted to 2025-10-04 (day and month swapped) because day-first parsing was applied to every format.
**What I did:** Applied the fix so year-first dates are parsed separately, and recorded the issue in `test-log.md`.

**Prompt:**
> Write a README for this project with features, technologies, setup steps, sample dataset description, screenshots and future enhancements.

**What it produced:** The first version of `README.md`.
**What I did:** Corrected the structure section, added the screenshots, and fixed the captions to match the images.

---

## Reflection

- **What worked well:** AI helped me build the cleaning functions and the Streamlit layout quickly, and helped me find a date-parsing bug I had missed.
- **What I had to verify myself:** Every cleaning rule and every number in the Before/After comparison, because AI-generated code can look correct and still give wrong results (for example the date bug).
- **What I learned:** Data cleaning needs testing on real edge cases, ambiguous formats such as day-first versus month-first dates need clear assumptions, and a rule-based approach can be more reliable than an AI API for a simple, repeatable task.
