# LenRaiDee

A data-driven game discovery and recommendation platform powered by Steam data.

## Project Status

Under active development (initial setup complete).

Currently implemented:
- Python virtual environment (`.venv`) workflow and `requirements.txt` (`requests`, `pytest`)
- Initial package layout (`collector/__init__.py`, `tests/`)
- Python `.gitignore` rules verified for `.venv/`, `.env`, `__pycache__/`, `.pytest_cache/`, and `data/raw/`

Next step: build the Steam player-count collector starting with 3 sample games.

## Planned Features

- Automated Steam data collection with timestamps and explicit failure logging
- Clear separation between missing data (`NULL`) and zero players (`0`)
- Historical player snapshots, reviews, and game news stored in PostgreSQL
- Idempotent data loading and backfill scripts (re-running does not create duplicate rows)
- Game filtering, popularity rankings, trending metrics, and Bayesian review scores
- Evidence-based game recommender (5 modes) with clear explanations for each suggestion
- Lightweight React interface for exploring games, viewing data freshness, and picking a game

## Tech Stack

- **Data Collection & Processing:** Python, Requests, Steam API, Raw Analytical SQL
- **Backend (planned):** FastAPI, PostgreSQL
- **Frontend (planned):** React, Vite, TypeScript, Tailwind CSS
- **Testing:** pytest
- **Infrastructure (planned):** Docker, Docker Compose, GitHub Actions

## Project Structure

```text
LenRaiDee/
  collector/
    __init__.py         Data collection package
  tests/                Automated test suite (pytest)
  requirements.txt      Pinned Python dependencies
  .gitignore
  README.md
```

## Getting Started

Prerequisites: Python 3.10+ on Windows PowerShell.

Create and activate a virtual environment:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

Install dependencies and verify there are no version conflicts:

```powershell
python -m pip install -r requirements.txt
python -m pip check
```

## Data Scope and Limitations

- Rankings and statistics cover only the tracked set of Steam games and recorded snapshots, not all of Steam.
- When the Steam API fails or returns missing data, values are recorded as `NULL` rather than `0`.
- Snapshots collected on a schedule reflect those specific collection times, not continuous 24-hour averages.
- Documentation and features are updated only as they are implemented and verified.
