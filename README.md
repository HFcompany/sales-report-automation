# Sales Report Automation (Excel)

This project is a Python automation script that downloads a sales report from Google Drive, processes the data from an Excel file, and sends a summary via email.

## Overview

The automation simulates a real-world workflow where repetitive tasks such as downloading reports, analyzing data, and sending updates can be executed without manual intervention.

## Features

* Automates browser interaction using PyAutoGUI
* Downloads a sales report from Google Drive
* Processes Excel data using Pandas
* Calculates total revenue and total quantity sold
* Sends an email with a summary of the results

## Technologies

* Python
* PyAutoGUI
* Pandas
* Pyperclip

## Project Structure

```
sales-report-automation/
│
├── main.py
├── Vendas - Dez.xlsx
└── README.md
```

## How It Works

1. Opens Google Chrome
2. Navigates to a Google Drive folder
3. Downloads the Excel file
4. Reads the file using Pandas
5. Computes key metrics
6. Sends an email with the results

## Setup

Install the required dependencies:

```
pip install pyautogui pandas pyperclip openpyxl
```

Run the script:

```
python main.py
```

## Notes

* This project uses screen-based automation. Mouse coordinates may need to be adjusted depending on screen resolution.
* The browser window should be maximized before execution.
* The Excel file is expected to be located in the Downloads folder with the name:

```
Vendas - Dez.xlsx
```

* Update the recipient email address in the script before running.

## Limitations

* Depends on screen positioning (PyAutoGUI)
* Sensitive to layout changes in browser interfaces
* Uses fixed waiting times (`time.sleep`)

## Future Improvements

* Replace PyAutoGUI with Selenium for more robust automation
* Implement dynamic file detection
* Improve exception handling
* Add logging system

## Author

Hawnyr Freitas
