# CodeAlpha Web Scraping Project

## Project Overview
This project was completed as part of the CodeAlpha Data Analytics Internship.

The objective is to collect book information from the practice website [Books to Scrape](https://books.toscrape.com/) using Python and BeautifulSoup.

The collected information is cleaned, organized, and stored in CSV format for further analysis.

## Technologies Used
- Python
- Requests
- BeautifulSoup
- Pandas
- HTML
- CSV

## Dataset Information

The project collects data from the Books to Scrape website.

The dataset contains 1,000 book records with the following attributes:

1. Title
2. Price
3. Availability
4. Rating
5. Product URL

## Project Structure

```text
CodeAlpha_WebScraping/
├── scraper.py
├── clean_data.py
├── quality_report.py
├── data/
│   ├── scraped_data.csv
│   ├── cleaned_data.csv
│   └── data_quality_report.txt
├── README.md
└── requirements.txt
```

## Data Cleaning
- Checked missing values.
- Checked duplicate records.
- Removed duplicate records.
- Removed records with missing essential information.
- Converted prices into numeric format.
- Saved the cleaned dataset separately.

## Results
- Total books scraped: 1,000
- Total columns: 5
- Missing values after cleaning: 0
- Duplicate records after cleaning: 0

## How to Run

Install the required libraries:

```bash
pip install -r requirements.txt
```

Run the scraper:

```bash
python scraper.py
```

Run data cleaning:

```bash
python clean_data.py
```

Generate the quality report:

```bash
python quality_report.py
```

## Output Files
- scraped_data.csv
- cleaned_data.csv
- data_quality_report.txt

## Internship
Completed as part of the CodeAlpha Data Analytics Internship.

**Author:** Ramya Jagadish.