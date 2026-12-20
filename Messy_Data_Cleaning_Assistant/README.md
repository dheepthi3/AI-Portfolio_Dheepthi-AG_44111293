# 🧹 Messy Data Cleaning Assistant

A Python web application built with **Streamlit** and **Pandas** that cleans messy datasets, detects data quality issues, and generates downloadable cleaning reports.

## 🚀 Features

- **Upload Dataset:** Upload a CSV file, or use the built-in sample dataset.
- **Automatic Data Cleaning:** Standardizes names, emails, phone numbers, cities, and dates in one click.
- **Manual Corrections:** Review suggested corrections and apply only the ones you approve.
- **Duplicate Removal:** Identify and remove duplicate records.
- **Data Quality Analysis:** Detect missing values, invalid emails, invalid dates, and invalid phone numbers.
- **Before / After Comparison:** See exactly what cleaning changed.
- **Smart Data Analysis:** Rule-based insights and cleaning recommendations.
- **Data Visualization:** Charts for missing values, city distribution, and invalid data.
- **Audit Log:** Track every cleaning action and download it as CSV.
- **PDF Report:** Download a professional data cleaning report.
- **CSV Export:** Download the cleaned dataset.

## 🛠️ Technologies Used

- Python 3
- Streamlit
- Pandas
- ReportLab


## 🎓 Skills Learned

Through this project, I gained practical experience in:

- **Python Programming:** Writing functions, handling errors, and developing applications.
- **Data Cleaning:** Handling missing values, removing duplicates, and standardizing inconsistent data.
- **Pandas:** Reading, processing, transforming, and analyzing datasets.
- **Streamlit:** Building interactive web applications and dashboards.
- **Data Visualization:** Creating charts to understand data quality and patterns.
- **Prompt Engineering:** Designing effective AI prompts to generate useful coding suggestions.
- **Debugging:** Identifying errors, understanding error messages, and fixing Python bugs.
- **Git and GitHub:** Managing project files, committing changes, and maintaining repositories.
- **Deployment:** Deploying Python applications using Streamlit Community Cloud.
- **Problem Solving:** Developing solutions for real-world messy data problems.


## 📁 Project Structure

```text
Messy_Data_Cleaning_Assistant/
│
├── app.py               # Streamlit application
├── generate_data.py     # Generates the sample messy dataset
├── requirements.txt
├── README.md
├── test-log.md          # Test cases and results
├── LICENSE
├── .gitignore
│
├── data/
│   └── messy_contacts.csv
│
├── prompts/
│   └── prompts.md       # AI prompts used while building the project
│
└── screenshots/         # Images used in this README
```

## ⚙️ Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/dheepthi3/AI-Portfolio_Dheepthi-AG_44111293.git
cd AI-Portfolio_Dheepthi-AG_44111293/Messy_Data_Cleaning_Assistant
```

### 2. Create a virtual environment

```bash
python -m venv venv
```

### 3. Activate the environment

Windows:
```bash
venv\Scripts\activate
```

macOS / Linux:
```bash
source venv/bin/activate
```

### 4. Install dependencies

```bash
pip install -r requirements.txt
```

### 5. Run the application

```bash
python -m streamlit run app.py
```

Open the local URL shown in your terminal (usually http://localhost:8501).

To regenerate the sample dataset: `python generate_data.py`

## 📊 Sample Dataset

`data/messy_contacts.csv` contains 123 synthetic records with these problems:

- Missing values
- Duplicate records
- Invalid email addresses
- Inconsistent phone number formats
- Different city spellings (e.g., `Chenai`, `CHENNAI`, `chennai`)
- Inconsistent date formats

All data is synthetic and contains no real personal information.

## 🔍 Before and After Example

| Field | Messy Input | Cleaned Output |
|-------|-------------|----------------|
| Name | `  ASHOK KUMAR  ` | `Ashok Kumar` |
| Phone | `+91 9876543210` | `9876543210` |
| City | `CHENNAI` | `Chennai` |
| Date | `May 20, 2025` | `2025-05-20` |
| City | `Hydrabad` | `Hyderabad` |
| Date | `2025/04/10` | `2025-04-10` |
| Phone | 09876543210 | 9876543210 |

### Results on the sample dataset

| Metric | Before | After |
|--------|--------|-------|
| Records | 123 | 120 |
| Duplicate rows | 3 | 0 |
| Invalid dates | 42 | 40 |
| Invalid emails | 47 | 46 |
| Invalid phones | 28 | 13 |

Some problems (missing values, impossible dates like `31/13/2025`, invalid phone numbers) cannot be fixed automatically because the correct value is unknown, so the app flags them for manual review instead of guessing.

## ⚠️ Assumptions and Limitations

- Ambiguous dates such as `04-10-2025` are interpreted as day-first (DD-MM-YYYY).
- Only CSV files are supported.
- City correction covers common misspellings built into the app.
- Smart Data Analysis uses predefined Python rules and does not require an external AI API or API key.

## 🧪 Testing

See [test-log.md](test-log.md) for the test cases, results, and bugs found and fixed.

## 🎯 Project Objective

To simplify data cleaning by providing an interactive application that helps users identify, correct, analyze, and export messy datasets.

## 👩‍💻 Developed As

A college project demonstrating Python programming, data preprocessing, data quality analysis, and interactive dashboard development.

## 📌 Future Enhancements

- Integration with a generative AI model for advanced cleaning suggestions.
- Support for Excel and additional file formats.
- More advanced data validation techniques.
- Customizable cleaning rules.

## 📸 Project Screenshots

### 1. Upload and Dataset Overview
![Upload and Dataset Overview](screenshots/01-dashboard.png)

### 2. Original Dataset and Automatic Cleaning Section
![Original Dataset](screenshots/02-dashboard.png)

### 3. Missing Values Report and Cleaning Suggestions
![Missing Values and Suggestions](screenshots/03-dashboard.png)

### 4. Duplicate Removal and Final Cleaned Dataset
![Duplicate Removal and Cleaned Dataset](screenshots/04-dashboard.png)

### 5. Before and After Comparison
![Before and After Comparison](screenshots/05-dashboard.png)

### 6. Audit Log, Smart Analysis and PDF Report
![Audit Log, Analysis and PDF Report](screenshots/06-dashboard.png)

### 7. Data Quality Improvement and Visualization
![Data Quality Improvement](screenshots/07-dashboard.png)

### 8. City Distribution and Invalid Data Charts
![City Distribution](screenshots/08-dashboard.png)

### 9. Download Cleaned Dataset
![Download Cleaned Dataset](screenshots/09-dashboard.png)
