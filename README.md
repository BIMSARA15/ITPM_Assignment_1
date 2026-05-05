# 🧪 IT3040 Assignment 1 - Transliteration Accuracy Testing

**Student ID:** IT23322776

**Module:** IT3040-ITPM

**Project:** Pixelssuite Chat Translator Automation

This repository contains an automated Playwright testing suite designed to evaluate the transliteration accuracy of the Pixelssuite Chat Translator. It executes 50 specific negative test cases to validate how the application handles complex Singlish inputs.

---

## ⚠️ Important Note for Evaluators

**Please Read Before Running:**

- Focus on Negative Testing: This assignment explicitly requires testing "Negative Scenarios" (identifying inputs where the website fails to translate chat-style Singlish into Sinhala correctly).
- The Expected Result: The terminal will report tests as FAIL or output a mismatch. This is INTENTIONAL and SUCCESSFUL.
- A "Fail" status means the automation successfully detected that the website's transliteration engine outputted incorrect Sinhala text, fulfilling the assignment's objective.

---

## 🛠️ Step 1: Prerequisites

Ensure you have the following installed on your system:

- Python 3.11 or higher: Download Here
- Google Chrome: (Recommended browser for testing)
- VS Code: Download Here (Recommended editor)

---

## 🚀 Step 2: Installation

1. Download this project repository and unzip it to a local drive (e.g., your D: drive).
2. Open your Command Prompt or VS Code Terminal.
3. Navigate to the extracted folder using the `cd` command (e.g., `cd /d D:\test_automation`).
4. Run the following commands one by one to install the required dependencies:

```bash
pip install -U pip
pip install playwright openpyxl
playwright install chromium
```

---

## 🏃 Step 3: Run the Tests

Pre-flight Check: To execute the automation script and write the results to the Excel file, ensure all instances of `Assignment 1 - Test cases.xlsx` are closed on your machine.

Then, run the following command in your terminal from the project directory:

```bash
python test_automation.py --excel "Assignment 1 - Test cases.xlsx" --url "https://www.pixelssuite.com/chat-translator" --wait-ms 5000 --type-delay-ms 80 --slow-mo-ms 200 --save-every 1 --keep-open
```

**Note on Network Latency:** If you experience high server latency from the target website causing incorrect data entry, you can increase the `--wait-ms 5000` parameter to `--wait-ms 12000` to allow the website more time to load the translation before scraping.
  