# Recreating the Project

---

The anonymized data we used in our analysis will be in `/data` allowing you to just rerun the analysis. If you want to do a full recreation this page will provide all the information on how to use our scripts.

## Python Environment
Poetry is officially supported if you want to use a venv.

- [Poetry Docs](https://python-poetry.org/docs/basic-usage/)

- Install Dependencies: `poetry install`

Conda works, but is not officially setup.

## Data Collection

The first step in collecting data is scraping the data from Twitter using SNScrape. The main initial scraping script`data_scrape/scrape_topic.py` should be ran as a `__main__` script, and will prompt a user to provide topic, tweet amount, and name for the `.csv` output in `/data`.

Since we are demonstrating the risks and danger of data we also use `data_scrape/TODO(adding from dev soon)` to collect data from people who had location data on any tweets in GeoJSON format. This script will prompt a user for the amount of tweets per user and will give progress updates. Once the script is finished it will provide an output `.csv` that contains all the users with location data. 

## Data Cleaning

Data cleaning has two sections, data anonymization and analysis cleaning. Since location data is sensitive we want to show an extreme example, but still be respectful of people's information. The data used in analysis and reports should not be able to easily identify the person.

### Data Anonymization

For the purpose of privacy to the user data we collected all showing of user attached coordinates is set with a userid we created and randomized order. 
