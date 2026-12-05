<p align="center">
  <img src="assets/readme/hero.svg" alt="CSW — AI Customer Sentiment Watchdog" width="100%" />
</p>

<p align="center">
  <strong>Flask customer-feedback sentiment dashboard with DeepSeek via OpenRouter, offline fallback analysis, and Chart.js visualizations.</strong>
</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-blue.svg" alt="License: MIT" /></a>
  <img src="https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white" alt="Python 3.10+" />
  <img src="https://img.shields.io/badge/Flask-2.3-000000?logo=flask&logoColor=white" alt="Flask" />
  <img src="https://img.shields.io/github/last-commit/aswinkj2006/CSW" alt="Last Commit" />
</p>

---

## Overview

**CSW (AI Customer Sentiment Watchdog)** ingests CSV customer support tickets (`ticket_id`, `message`, `date`, `time`), classifies sentiment, emotion, urgency, category, and language using **DeepSeek** via OpenRouter (with an offline fallback when no API key is configured), and renders interactive trends in a Chart.js dashboard.

## Features

- **CSV Ticket Ingestion (`templates/upload.html`, `sample_template.csv`)**: Upload support ticket CSVs up to 16 MB.
- **Structured AI Triage (`app.py`)**: Outputs sentiment, confidence score, emotion, urgency (`low`/`medium`/`high`), category (`product`/`service`/`delivery`/`technical`/`billing`), detected language, and English translation.
- **Offline Fallback**: Automatically falls back to local rule-based sentiment scoring when `OPENROUTER_API_KEY` is not set.
- **Interactive Dashboard (`templates/dashboard.html`)**: Chart.js visualizations with filtering and sorting.

## Tech Stack

| Layer | Technology |
|---|---|
| Backend | Python, Flask, `pandas`, `python-dotenv`, `gunicorn` |
| AI | OpenRouter API (`deepseek/deepseek-chat`) + local fallback |
| Frontend | HTML5, Chart.js |

## Getting Started

```bash
git clone https://github.com/aswinkj2006/CSW.git
cd CSW
pip install -r requirements.txt
```

Create a `.env` file in the root directory (optional for AI mode):

```env
OPENROUTER_API_KEY=your_api_key_here
SENTIMENT_WATCH_SECRET=your_secret_key_here
```

Run the app:

```bash
python3 app.py
```

Open `http://localhost:5000` in your browser.

## Project Structure

```text
├── assets/readme/       # README hero SVG
├── templates/           # dashboard.html & upload.html
├── uploads/             # Sample/uploaded ticket CSVs
├── app.py               # Flask app, AIAnalyzer & routes
├── sample_template.csv  # Expected CSV schema template
├── test_tickets.csv     # Sample ticket dataset
├── Procfile             # Gunicorn deployment entrypoint
└── requirements.txt     # Python dependencies
```

## License

This project is licensed under the [MIT License](LICENSE).

## Author

**Aswin K J** — [@aswinkj2006](https://github.com/aswinkj2006)
