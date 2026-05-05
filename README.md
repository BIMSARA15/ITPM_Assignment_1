# Chat Translator Automation

This Playwright script automates transliteration accuracy testing for the Pixelssuite Chat Translator.

## How to Install Dependencies
1. Install Python 3.11 or higher.
2. Open your terminal in this directory.
3. Run: `pip install playwright openpyxl`
4. Run: `playwright install chromium`

## How to Run the Tests
Run the following command in the terminal:
`python test_automation.py --excel "Assignment 1 - Test cases.xlsx" --url "https://www.pixelssuite.com/chat-translator" --wait-ms 5000 --type-delay-ms 80 --slow-mo-ms 200 --save-every 1 --keep-open`