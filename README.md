# 📄 SEC EDGAR 10-K Text Extraction Pipeline

## Overview

This script implements an **exploratory data pipeline to extract structured sections from SEC EDGAR 10-K filings**.

It processes SEC `master.idx` index files to identify 10-K filings, downloads the corresponding filing documents, cleans raw filing text, and heuristically extracts key sections such as **Business Overview, Risk Factors, and MD&A**.

Due to historical formatting inconsistencies in EDGAR filings, the extraction logic relies on **regex-based heuristics, fallbacks, and pattern normalization** rather than a single rigid parser.

---

## Key Features

- Parses SEC `master.idx` files to identify 10-K filings
- Constructs and downloads filing URLs from EDGAR archives
- Handles:
  - HTML entities and malformed markup
  - Table of contents removal
  - PART I / Item numbering inconsistencies
- Extracts major 10-K sections including:
  - Item 1 – Business
  - Item 1A – Risk Factors
  - Item 1B – Unresolved Staff Comments
  - Item 1C – Cybersecurity
  - Item 2 – Properties
  - Item 3 – Legal Proceedings
  - Item 4 – Mine Safety Disclosures
  - Item 5 – Market Information
  - Item 7 – MD&A
  - Item 7A – Market Risk
- Outputs structured CSV and Excel files for downstream analysis

---

## Data Source

- **SEC EDGAR**  
  https://www.sec.gov/Archives/edgar/full-index/

The pipeline assumes that quarterly `master.idx` files have already been downloaded locally.

---

## How the Pipeline Works

### 1. Index File Processing
- Reads multiple quarterly `master.idx` files downloaded from the SEC EDGAR index
- Parses the pipe-delimited index format
- Filters filings to include only **Form Type = 10-K**
- Constructs full EDGAR filing URLs from the filename field
- Extracts and stores filing year metadata

---

### 2. Filing Download & Request Handling
- Downloads raw filing text from EDGAR using HTTP requests
- Adds browser-like `User-Agent` headers to reduce blocking
- Implements retry logic for transient failures (e.g., 503 errors)
- Processes filings as plain text rather than structured HTML due to historical inconsistencies

---

### 3. Text Cleaning & Normalization
- Decodes HTML entities and malformed character encodings
- Removes HTML tags, comments, and excessive whitespace
- Normalizes line breaks and indentation
- Detects and removes **Table of Contents** sections when present
- Handles historical formatting variations such as:
  - `Item l.` vs `Item 1.`
  - Numeric vs Roman numeral item numbering
  - Inconsistent PART I boundaries

---

### 4. Section Boundary Detection
- Uses regex-based heuristics to identify the start of each Item section
- Supports:
  - Standard numeric items (e.g., Item 1, Item 1A)
  - Roman numeral formats (e.g., Item I, Item VII)
- Applies contextual checks to avoid false positives caused by inline references

---

### 5. Section Extraction Logic
- Extracts text between consecutive Item headers
- Applies validation checks on extracted text length and content
- Uses fallback scans for short or malformed sections
- Cleans extracted section text before storing results

---

### 6. Output Generation
- Writes structured outputs to CSV and Excel formats
- Each row corresponds to a single 10-K filing
- Each extracted Item is stored in a dedicated column for downstream analysis
  
## Disclaimer


- SEC EDGAR filings vary significantly across:
  - Filing years
  - Companies
  - Reporting standards
- Section extraction relies on **heuristic, regex-based logic** and may not be 100% accurate
- The output should be **validated before use** in financial, legal, or production systems


Please review and comply with the SEC EDGAR terms of use before scraping or redistributing filing data.

