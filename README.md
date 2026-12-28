<div align="center">

# COVID-19 Country Data Dashboard

**A multi-page Streamlit web app for exploring, visualising, managing, and asking AI questions about global COVID-19 statistics.**

Python · Streamlit

[Demo Video](https://youtu.be/RjaECfz2Kd0)

</div>

---

## About

The COVID-19 Country Data Dashboard provides a single, protected web interface for viewing and managing country-level pandemic data instead of working directly with raw API JSON or CSV files. It is built for users who want to filter, chart, update, and ask quick questions about global statistics. The dataset contains 231 country records (country, continent, cases, deaths, and population) sourced from the [disease.sh COVID-19 Countries API](https://disease.sh/v3/covid-19/countries).

## Features

- **Secure login** – registration and sign-in with bcrypt-hashed passwords
- **SQLite database** – full CRUD using parameterised queries
- **Data page** – search and sort records stored in SQLite
- **Dashboard page** – interactive continent filters, headline metrics, and bar/line charts built with Streamlit
- **Manage page** – add, edit, and delete country records from the browser
- **AI chat page** – ask questions about a summary of the data using Groq (`llama-3.3-70b-versatile`) or OpenAI (`gpt-4o-mini`) via the `openai` library
- **External data** – fetched and loaded automatically from the disease.sh REST API

## Tech Stack

| Area | Tools |
| :--- | :--- |
| Language | Python 3.11+ |
| Web app | Streamlit |
| Database | SQLite |
| Security | bcrypt, Streamlit secrets |
| Data | pandas, requests |
| AI | Groq / OpenAI API (`openai` Python client) |
| Testing | pytest |

## Getting Started

**Prerequisites:** Python 3.11+ and Git.

```bash
git clone [https://github.com/Mufwa-Zimba/CST1510_CW2.git](https://github.com/Mufwa-Zimba/CST1510_CW2.git)
cd CST1510_CW2
python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
python -m pip install -r requirements.txt
python fetch_data.py               # download the data into DATA/raw.csv
python load_data.py                # load it into DATA/app.db
streamlit run main.py              # start the app
```

To run the offline automated test suite:

```bash
python -m pytest
```

### Configuration

API keys are stored in `.streamlit/secrets.toml` (copy from `.streamlit/secrets.toml.example`). **Never commit this file.**

```toml
AI_API_KEY = "your-key-here"
```

*(The app still runs without an API key; the Ask AI page will display setup instructions instead of crashing.)*

## Usage

1. **Register** a new account and **log in** on the Home page.
2. Open the **Data** page to search and sort all 231 country records.
3. Open the **Dashboard** page to filter by continent and explore metrics and charts.
4. Open the **Manage** page to add, edit, or delete records.
5. Open the **Ask AI** page to ask questions about the dataset summary.

## Project Structure

```text
CST1510_CW2/
├── main.py                      # Streamlit entry point (login / register / home)
├── pages/
│   ├── 1_Data.py                # Search and sort table view
│   ├── 2_Dashboard.py           # Filters, metrics and charts
│   ├── 3_Manage.py              # Add, edit and delete records
│   └── 4_Ask_AI.py              # AI chat assistant
├── app_model/
│   ├── __init__.py              # Package marker
│   ├── ai.py                    # Data summary builder and AI client
│   ├── db.py                    # Database connection
│   ├── records.py               # CRUD functions for records
│   ├── schema.py                # Table definitions
│   ├── session.py               # Streamlit session state helpers
│   └── users.py                 # User registration and login (bcrypt)
├── tests/
│   └── test_project.py          # Offline pytest test suite
├── DATA/
│   ├── raw.csv                  # Cleaned CSV fetched from the API
│   └── app.db                   # SQLite database (local only, ignored by Git)
├── fetch_data.py                # Downloads and cleans data from the API
├── load_data.py                 # Loads DATA/raw.csv into SQLite
├── .streamlit/
│   ├── secrets.toml.example     # Placeholder key template
│   └── secrets.toml             # API keys (not committed)
├── requirements.txt
├── .gitignore
└── README.md
```

## Security

- Passwords are hashed and salted with **bcrypt**; plain-text passwords are never stored.
- All SQL uses **parameterised queries** (`?` placeholders) and column-name checks to prevent SQL injection.
- API keys are kept in `.streamlit/secrets.toml`, which is listed in `.gitignore` alongside `DATA/app.db` and `DATA/users.txt`.
- Protected pages call `require_login()` to check `st.session_state` and stop rendering for logged-out users.

## Author

**Mufwa Daniel Zimba** · M01143418 · [Mufwa-Zimba](https://github.com/Mufwa-Zimba)  
Built for **CST1510**, Middlesex University.

## Acknowledgements

- **Data:** [disease.sh COVID-19 Countries API](https://disease.sh/v3/covid-19/countries)
- **Libraries:** [requests](https://docs.python-requests.org/en/latest/index.html), [Streamlit](https://docs.streamlit.io/), [bcrypt](https://pypi.org/project/bcrypt/), [pandas](https://pandas.pydata.org/), openai, pytest
- **Generative AI:** I used AI for assistance debugging when the methods were not working. I also used assistance with understanding the classes and objects in my code in more depth. Finally, I used AI assistance to clean up my `README.md` to ensure it is user friendly.
