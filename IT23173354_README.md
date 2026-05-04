# Transliteration Accuracy Testing

## Project Description

This project tests the accuracy of a Singlish-to-Sinhala transliteration web application using automated testing with Playwright.

The automation script reads test cases from an Excel file, enters Singlish input into the web application, captures the Sinhala output, compares it with the expected output, and updates the test result status.

## Technologies Used

- Python
- Playwright
- OpenPyXL
- Microsoft Excel
- Singlish-to-Sinhala Transliteration Web Application

## Project Structure

```text
IT23173354/
+-- IT23173354_test_automation.py
+-- IT23173354_Assignment_1_Test_cases.xlsx
+-- IT23173354_requirements.txt
+-- IT23173354_repo_link.txt
+-- IT23173354_README.md
```

## Setup Instructions

Install the required Python packages:

```bash
pip install playwright openpyxl
```

Install Playwright browser dependencies:

```bash
playwright install
```

## How to Run the Script

Run the automation script using the following command:

```bash
python IT23173354_test_automation.py --excel "IT23173354_Assignment_1_Test_cases.xlsx" --url "https://www.pixelssuite.com/chat-translator"
```

## Testing Details

- The project includes 50 negative test cases.
- All test cases result in FAIL.
- The test cases cover all 24 Singlish input types.
- The script captures the actual Sinhala output from the website.
- The captured output is compared with the expected output in the Excel sheet.
- The final status is written as PASS or FAIL.

## Observations

- Some outputs may show system issues such as `Failed to fetch`.
- The transliteration system shows weaknesses with:
  - Slang words
  - Mixed English and Sinhala text
  - Emojis
  - Repeated letters
  - Short-form Singlish words
  - URLs and email addresses

## Repository Information

The GitHub repository link is included in the `IT23173354_repo_link.txt` file.

## Author

**Student Name:** Dilum Randira  
**Registration Number:** IT23173354  
**Module:** IT3040 - ITPM   
**Assignment:** Assignment 1 - Transliteration Accuracy Testing
