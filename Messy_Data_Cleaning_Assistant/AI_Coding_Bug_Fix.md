
# AI Coding – Bug Identification and Fix

## Project
AI-60 Messy Data Cleaning Assistant

## AI Tool Used
ChatGPT

## Objective
To identify and fix a Python error in the sample dataset loading section of my Streamlit application.

## 1. Problem Identified

During testing, the application showed the following error:

NameError: name 'sample_path' is not defined

The error occurred because the variable `sample_path` was accessed before it was defined when handling the sample dataset.

## 2. Prompt Used

"Analyze this Python error in my Streamlit application: NameError: name 'sample_path' is not defined. Identify the reason for the error and suggest a corrected code implementation."

## 3. Before Fix

The application attempted to check whether the sample dataset file existed without ensuring that the `sample_path` variable had been initialized.

## 4. Corrected Code

```python
elif use_sample:
    sample_path = os.path.join(
        os.path.dirname(os.path.abspath(__file__)),
        "data",
        "messy_contacts.csv"
    )

    if os.path.isfile(sample_path):
        source_name = "messy_contacts.csv"
        try:
            df = pd.read_csv(
                sample_path,
                dtype=str,
                keep_default_na=False
            )
        except Exception as error:
            st.error(f"Unable to read sample dataset: {error}")
    else:
        st.error("Sample dataset not found. Check the data folder.")
```

## 5. Bug Fix Explanation

The variable `sample_path` is now defined inside the sample dataset selection block before it is used.

The application also checks whether the file exists and handles file-reading errors.

## 6. Testing and Result

- Before fixing: Application encountered a NameError.
- After fixing: Application opened successfully.
- Sample dataset: Loaded successfully.
- Live deployment: Successfully opened after correcting the Streamlit repository configuration.

## 7. Skills Learned

- Python debugging
- Variable scope and initialization
- File path handling
- Exception handling
- AI-assisted coding
- Testing and deployment

## Conclusion

With the help of ChatGPT, I identified the cause of the Python error, implemented a correction, and tested the application successfully. This experience improved my debugging and problem-solving skills.
