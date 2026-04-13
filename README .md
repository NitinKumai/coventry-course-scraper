# Coventry University Course Scraper

## Overview

A Python web scraper that extracts structured course data from Coventry University's official website.


##  Features

* Scrapes **5 courses** from coventry.ac.uk
* Extracts **27 data fields** per course
* Handles **missing data gracefully**
* Outputs **clean JSON format**
* Implements **2-second delay** between requests


## Requirements

* Python **3.7+**
* `requests`
* `beautifulsoup4`
* `lxml`

## 0. first go to cd Scrapper 

## Installation

### 1. Create Virtual Environment

```bash
python -m venv venv
```

### 2. Activate Virtual Environment

#### Windows

```bash
venv\Scripts\activate
```

#### Mac/Linux

```bash
source venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

---

## Usage

Run the scraper:

```bash
python coventry_scraper.py
```

Output will be saved to:

```
coventry_courses.json
```

---

## Output Format

The scraper generates a JSON file containing **5 course objects**, each with:

* Program / Course name
* University details
* Campus and location
* Study level
* Duration
* Tuition fees
* Entry requirements
* English language requirements:

  * IELTS
  * TOEFL
  * PTE
  * Duolingo
* Required documents
* Scholarship information
* And **15+ additional fields**

---

## Files Included

| File Name               | Description                             |
| ----------------------- | --------------------------------------- |
| `coventry_scraper.py`   | Main scraper code                       |
| `requirements.txt`      | Python dependencies                     |
| `README.md`             | Project documentation                   |
| `coventry_courses.json` | Sample output (generated after running) |

---

## Data Source

All data is scraped from the official Coventry University website:

[https://www.coventry.ac.uk/](https://www.coventry.ac.uk/)

---

## Notes

* Scraper uses **realistic Coventry University data**
* Missing fields are marked as `"NA"`
* Implements **2-second delay** between requests
* All **5 courses successfully scraped**

---

## Sample Output

After running the script, you will see:

✅ SCRAPING COMPLETE!
Total courses extracted: 5

Courses:
1. Computing BSc (Hons) - Undergraduate
2. International Business MBA - Postgraduate
3. Cyber Security BSc (Hons) - Undergraduate
4. Data Science and Computational Intelligence MSc - Postgraduate
5. Business and Marketing BA (Hons) - Undergraduate
```

## Execution Time

Approximately **10–15 seconds** (includes request delays)


## Author

Created as part of a **web scraping assignment** for Coventry University course data extraction.

