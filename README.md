# Real-Time Opportunity Extraction Module

> A Django-powered web application that automatically scrapes university websites for internships, scholarships, fellowships, and research opportunities — and surfaces them in a clean, searchable dashboard.

**Developed by [Rajvardhan Mall](https://github.com/rajvardhanmall)**

---

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
  - [Prerequisites](#prerequisites)
  - [Installation](#installation)
  - [Running the Server](#running-the-server)
- [Usage](#usage)
  - [Seeding Universities](#seeding-universities)
  - [Manual Scrape](#manual-scrape)
  - [REST API](#rest-api)
- [Configuration](#configuration)
- [Screenshots](#screenshots)
- [License](#license)

---

## Overview

The **Real-Time Opportunity Extraction Module** is an automated web-scraping system built on Django. It monitors configured university websites at regular intervals, detects new postings, classifies them by category (internship, scholarship, fellowship, research), and presents them through a responsive dashboard — complete with analytics and audit logs.

The scheduler runs silently in the background; whenever a page changes, the system extracts fresh opportunities and marks them as **New** so nothing slips through unnoticed.

---

## Features

| Feature | Description |
|---|---|
| **Automated Scraping** | APScheduler triggers scrapes at a configurable interval (default: 30 min) |
| **Change Detection** | MD5 content hashing avoids reprocessing unchanged pages |
| **Smart Classification** | Keyword-based classifier assigns categories automatically |
| **Dashboard** | Live stats — total universities, total & new opportunities, recent activity |
| **Opportunities Browser** | Full-text search, filter by university and category |
| **Analytics** | Bar, pie, and line charts (7-day trend, per-university, per-category) |
| **Scrape Logs** | Per-university audit trail with status (`success` / `failed` / `no_change`) |
| **Manual Trigger** | Scrape a single university or all universities on demand from the UI |
| **REST API** | JSON endpoint for programmatic access to opportunities |
| **Admin Panel** | Django admin for full CRUD over universities, opportunities, and logs |

---

## Tech Stack

| Layer | Technology |
|---|---|
| Backend | Python 3, Django 4.2+ |
| Scraping | Requests, BeautifulSoup4, lxml |
| Scheduling | APScheduler 3.x (BackgroundScheduler) |
| Database | SQLite (drop-in replacement with PostgreSQL/MySQL) |
| Frontend | HTML5, CSS3, JavaScript (vanilla), Chart.js |
| Templating | Django Templates |

---

## Project Structure

```
Real-Time-Opportunity-Extraction-Module/
│
├── manage.py
├── requirements.txt
├── db.sqlite3
│
├── opportunity_system/          # Django project settings
│   ├── settings.py
│   ├── urls.py
│   └── wsgi.py
│
├── core/                        # Main application
│   ├── models.py                # University, Opportunity, ScrapeLog
│   ├── views.py                 # All page & API views
│   ├── scraper.py               # Fetching, parsing & saving logic
│   ├── scheduler.py             # APScheduler setup
│   ├── urls.py                  # URL routing
│   ├── admin.py                 # Admin registrations
│   └── management/commands/
│       ├── seed_data.py         # Populate initial universities
│       └── run_scraper.py       # CLI scrape trigger
│
├── templates/                   # HTML templates
│   ├── base.html
│   ├── home.html
│   ├── universities.html
│   ├── opportunities.html
│   ├── analytics.html
│   └── logs.html
│
└── static/
    ├── css/style.css
    └── js/main.js
```

---

## Getting Started

### Prerequisites

- Python 3.10+
- pip

### Installation

```bash
# 1. Clone the repository
git clone https://github.com/rajvardhanmall/Real-Time-Opportunity-Extraction-Module.git
cd Real-Time-Opportunity-Extraction-Module

# 2. Create and activate a virtual environment
python -m venv .venv

# Windows
.venv\Scripts\activate

# macOS / Linux
source .venv/bin/activate

# 3. Install dependencies
pip install -r requirements.txt

# 4. Apply migrations
python manage.py migrate

# 5. Seed initial university data
python manage.py seed_data

# 6. (Optional) Create a superuser for the admin panel
python manage.py createsuperuser
```

### Running the Server

```bash
python manage.py runserver
```

Open [http://127.0.0.1:8000](http://127.0.0.1:8000) in your browser.

The background scheduler starts automatically when Django starts. It will scrape all configured universities every **30 minutes** (configurable via `SCRAPE_INTERVAL_MINUTES` in `settings.py`).

---

## Usage

### Seeding Universities

The `seed_data` command populates the database with a default list of universities to monitor:

```bash
python manage.py seed_data
```

You can add more universities via the **Admin Panel** at `/admin/` or directly through the UI.

### Manual Scrape

```bash
# Scrape all universities from the CLI
python manage.py run_scraper
```

Or use the **"Check Now"** button on the Universities page to trigger an immediate scrape for a specific university, and **"Check All"** to scrape all at once.

### REST API

Fetch opportunities as JSON:

```
GET /api/opportunities/
```

**Query parameters:**

| Parameter | Description |
|---|---|
| `search` | Full-text search on title and description |
| `university` | Filter by university ID |
| `category` | One of `internship`, `scholarship`, `fellowship`, `research`, `other` |

**Example:**

```bash
curl "http://127.0.0.1:8000/api/opportunities/?category=internship&search=data"
```

---

## Configuration

Key settings in `opportunity_system/settings.py`:

| Setting | Default | Description |
|---|---|---|
| `SCRAPE_INTERVAL_MINUTES` | `30` | How often the scheduler scrapes all universities |
| `DATABASES` | SQLite | Swap to PostgreSQL/MySQL for production |
| `DEBUG` | `True` | Set to `False` in production |

---

## Screenshots

| Dashboard | Opportunities | Analytics |
|---|---|---|
| Live stats and recent activity | Searchable, filterable opportunity listings | Charts for trends, categories, and universities |

---

## License

This project is open-source and available under the [MIT License](LICENSE).

---

*Built with passion by **Rajvardhan Mall**.*
