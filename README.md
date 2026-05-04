# Test Automation for Singlish-Sinhala Chat Translator

## Overview
This repository contains a Playwright-based test automation suite designed to validate Singlish-to-Sinhala translation accuracy. The system reads test cases from an Excel file, executes them on the target web application, and records the results for evaluation.

## Prerequisites
* Python 3.8 or higher
* Microsoft Excel (to view results)

## Environment Setup

Follow these steps to configure the local environment and install required dependencies using a Python Virtual Environment.

### 1. Create a Virtual Environment
Navigate to the project root directory and run the following command:

```bash
# Windows
python -m venv venv

# macOS/Linux
python3 -m venv venv
```

### 2. Activate the Virtual Environment
```bash
# Windows
venv\Scripts\activate

# macOS/Linux
source venv/bin/activate
```

### 3. Install Required Dependencies
Once the environment is active, run these commands to install the automation framework:

```bash
pip install -U pip
pip install playwright openpyxl
playwright install chromium
```

## Test Execution

The automation script requires specific arguments to point to the Excel data source and the target URL. Use the following command to start the execution:

```bash
python IT23157682.py --excel "IT23157682.xlsx" --url "https://www.pixelssuite.com/chat-translator" --wait-ms 5000 --type-delay-ms 80 --slow-mo-ms 200 --save-every 1 --keep-open
```

### Parameter Explanations
* **--excel**: Specifies the path to the test case spreadsheet.
* **--url**: The web address of the translator application.
* **--wait-ms**: The duration (in milliseconds) the script waits for the translation to process.
* **--type-delay-ms**: The delay between keystrokes to simulate human input.
* **--slow-mo-ms**: Slows down the execution speed for visual monitoring.
* **--save-every**: Frequency of writing results back to the Excel file.
* **--keep-open**: Prevents the browser from closing automatically after the test run.

## Repository Structure

* `IT23157682.py`: The main execution script.
* `IT23157682.xlsx`: The spreadsheet containing 77 negative and positive test cases.
* `README.md`: System documentation and setup guide.
* `.gitignore`: Configured to exclude the `venv` folder and temporary system files.

## Important Notes
* Ensure the virtual environment is activated before running the script.
* The "Actual output" and "Status" columns in the Excel file will be automatically updated during the test run.
* Ensure a stable internet connection for the translator to process web-based requests.