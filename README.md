# Web of Science Scraper

Python scripts that use Selenium to automate a literature search on Web of Science. The script logs in through Clarivate, runs a search for a term and collects the matching articles.

## Files
- `scrapper_wos_new.py`: the latest version. It logs in, searches, reads the number of result pages, scrapes the articles and writes a log to `wos_scraper.log`.
- `scrapper_wos.py`, `scrapper_updated.py`, `new_six_march.py`: earlier versions of the same scraper
- `scrapper.py`: an experiment that fetches Google Scholar results with `scholarly`, `requests` and BeautifulSoup
- `selinium_tutorial.py`: a first Selenium test

## Run it
1. Install `selenium` and `python-dotenv`, and have Google Chrome installed.
2. Create a `.env` file with your own credentials:
   ```
   WOS_USERNAME=your_username
   WOS_PASSWORD=your_password
   ```
3. Run `python scrapper_wos_new.py`.

You need a Web of Science account, for example through a university. Follow Clarivate's terms of use when scraping.

## Built with
Python, Selenium, python-dotenv

*Archived (2025).*
