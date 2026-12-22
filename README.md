# Sales Metrics Pipeline

Python and Selenium script that logs into a call center dialer, downloads the daily sales reports, and files them by date. I built it to replace about 30 minutes a day of manual data entry.

## How it works
1. Logs into the dialer with credentials from a `.env` file
2. Opens the report page and picks the date and call type
3. Downloads each CSV and moves it to `data/raw/<date>/`

I ran it hourly with Windows Task Scheduler.

## Setup
1. Clone the repo
2. Create a virtual environment: `python -m venv venv`
3. Activate it: `venv\Scripts\activate`
4. Install dependencies: `pip install -r requirements.txt`
5. Copy `.env.example` to `.env` and add your credentials
6. Run it: `python src/scrapers/telephony_scraper.py`

The script creates `data/raw/` the first time it saves a report. It was written for one specific dialer, so the page names would need changing to use it anywhere else.

## Built with
Python, Selenium, webdriver-manager, python-dotenv
