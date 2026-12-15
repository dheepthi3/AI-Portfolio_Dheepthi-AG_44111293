# Test Log

**Project:** Messy Data Cleaning Assistant
**Tester:** Dheepthi AG
**Date:** 15-12-2026
**Environment:** Python 3, Streamlit 1.68.0, pandas 3.0.6, ReportLab 5.0.1
**Dataset:** `data/messy_contacts.csv` (123 records, 6 columns)

---

## 1. Application Startup

| # | Test | Expected | Result |
|---|------|----------|--------|
| 1 | Run `python -m streamlit run app.py` | App loads with no errors | ✅ Pass |
| 2 | Tick "Use our sample dataset automatically" | Sample data loads | ✅ Pass |
| 3 | Dataset overview | 123 records, 6 columns, 3 duplicate rows | ✅ Pass |

## 2. Automatic Cleaning ("Clean All Automatically")

| # | Test | Input | Output | Result |
|---|------|-------|--------|--------|
| 4 | Name formatting | `  ASHOK KUMAR  `, `ananya rao` | `Ashok Kumar`, `Ananya Rao` | ✅ Pass |
| 5 | Phone formatting | `09876543210`, `+91 9876543210`, `91-9876543210` | `9876543210` | ✅ Pass |
| 6 | City standardisation | `CHENNAI`, `Chenai`, `delhi` | `Chennai`, `Chennai`, `Delhi` | ✅ Pass |
| 7 | Date standardisation | `03-25-2025`, `May 20, 2025`, `15/02/2025` | `2025-03-25`, `2025-05-20`, `2025-02-15` | ✅ Pass |
| 8 | Duplicate removal | 3 duplicate rows | 0 duplicates | ✅ Pass |

## 3. Before and After Results

| Metric | Before | After |
|--------|--------|-------|
| Total records | 123 | 120 |
| Duplicate rows | 3 | 0 |
| Missing values | 27 | 27 |
| Invalid emails | 47 | 46 |
| Invalid dates | 42 | 40 |
| Invalid phones | 28 | 28 |
| Completeness | 96.34% | 96.25% |

**Note:** Missing values, most invalid emails, and invalid phones cannot be fixed
automatically because the correct value is unknown. These are flagged for manual
review instead. Completeness changes slightly because removing duplicate rows
changes the total cell count.

## 4. Edge Cases

| # | Test | Input | Expected | Result |
|---|------|-------|----------|--------|
| 9 | Impossible date | `31/13/2025` | Left unchanged and flagged invalid | ✅ Pass |
| 10 | Too-short phone | `12345` | Flagged invalid | ✅ Pass |
| 11 | Email without `@` | `missing-at.com` | Flagged invalid | ✅ Pass |
| 12 | Year-first date | `2025/04/10` | `2025-04-10` | ❌ Bug found: returned `2025-10-04` (day and month swapped) |
| 13 | City typo | `Hydrabad` | `Hyderabad` | ❌ Not corrected (city typo list is limited) |

## 5. Bugs Found and Fixes

| Bug | Cause | Fix |
|-----|-------|-----|
| Year-first dates (`YYYY/MM/DD`) had day and month swapped | `dayfirst=True` was applied to every date format | Parse year-first dates with `dayfirst=False` and all other formats with `dayfirst=True` |
| `Hydrabad` not corrected | Misspelling missing from the city correction list | Add it to the city mapping in `clean_city()` |

*(Update the "Result" for tests 12 and 13 to ✅ Pass after you apply and re-test the fixes.)*

## 6. Remaining Features to Verify

| # | Feature | Result |
|---|---------|--------|
| 14 | Upload your own CSV file | ⬜ To test |
| 15 | Manual corrections: approve suggestions, then apply | ⬜ To test |
| 16 | Remove Duplicate Records button | ⬜ To test |
| 17 | Reset to Original Dataset button | ⬜ To test |
| 18 | Generate Cleaning Audit Log and download CSV | ⬜ To test |
| 19 | Smart Data Analysis ("Analyze My Dataset") | ⬜ To test |
| 20 | Download Professional PDF Report opens correctly | ⬜ To test |
| 21 | Download Cleaned Dataset (CSV) | ⬜ To test |
| 22 | Charts display correctly | ⬜ To test |

## 7. Known Limitations

- Ambiguous dates such as `04-10-2025` are interpreted as day-first (DD-MM-YYYY).
- Only CSV files are supported.
- City correction covers only the common misspellings built into the app.
