# PDF to Table-Data

A small Python project to extract structured row data from a call history report and save it as CSV.

## Overview

This project uses `pdfplumber` to read PDF pages, split the page text into logical rows, and parse each record into fields. It handles a 3-line block format where each block contains:

- first line: LogID, POS, phone, timestamp, address, provider, ESN
- second line: Law / Fire / EMS / Class / LEC fields
- third line: CallTaker, Transfer, ParseID, CFSCount, TransferCount, Comments

Parsed results are collected into a `pandas` DataFrame and exported to `pdf_data.csv`.

## Requirements

- Python 3.8+
- `pdfplumber`
- `pandas`

## Installation

1. Create and activate a virtual environment:
   ```bash
   python -m venv .venv
   .venv\Scripts\activate
   ```

2. Install dependencies:
   ```bash
   pip install pdfplumber pandas
   ```

## Usage

1. Place the target PDF file in the project folder.
2. Open `pdf_data_extractor.ipynb`.
3. Run the notebook cells in order.
4. The output CSV will be written as:
   ```bash
   pdf_data.csv
   ```

## Notes

- The notebook assumes each PDF page contains 21 text lines and splits them into 7 blocks of 3 lines.
- The project uses a fixed provider list to identify network providers from the address text.
- If a page does not match the expected text length, it is logged in `errors`.
- The `errors` needs to be checked and processed later