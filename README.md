# ServiceNow Ticket Parser

A Python CLI tool that extracts structured user data from HTML-formatted columns in ServiceNow Excel exports.

## The Problem

ServiceNow ticket exports store all user information — full name, VDI pool assignment, login ID — in a single HTML-formatted column inside an Excel file. Extracting and reconciling this data manually when processing batches of new-hire tickets is slow and error-prone.

## What It Does

Reads a `.xlsx` ServiceNow export, parses the HTML content in the user info column using BeautifulSoup, and outputs a clean CSV with structured columns ready to cross-reference against Active Directory for VDI pool provisioning.

**Input:** ServiceNow `.xlsx` export with HTML-encoded user data  
**Output:** Clean `.csv` with `full_name`, `pool_name`, `username` columns

## Usage

```bash
# Basic
python snow_parser.py tickets.xlsx

# Custom output path
python snow_parser.py tickets.xlsx -o parsed.csv

# Custom column name
python snow_parser.py tickets.xlsx -c caller_info
```

## Example Output

| full_name | pool_name | username |
|---|---|---|
| Jane Smith | VDI-POOL-EMEA-01 | jsmith |
| John Doe | VDI-POOL-US-02 | jdoe |

## Requirements

```
pip install pandas openpyxl beautifulsoup4
```

## Context

Built to automate part of an enterprise VDI onboarding workflow — replacing a manual copy-paste process for reconciling ServiceNow ticket data against Active Directory group assignments.
