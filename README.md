# jobsearcher

ETL application for job offers. It extracts job offers from different sources, transforms the unstructured data into a unified format and loads the data into a dashboard. Agents filter and rank the best offers against the user's CV, and an agent can also tailor a CV to a specific job offer.

## Stack

- **Backend** (`backend/`): Python, FastAPI and Uvicorn, Typer CLI, MongoDB via PyMongo, LangChain with Anthropic and OpenAI providers, WeasyPrint and Markdown for document generation, pytest for tests.
- **Frontend** (`frontend/`): Angular 17, TypeScript and Tailwind CSS.

## Structure

- `backend/` — extraction, transformation, agents and API.
- `frontend/` — Angular dashboard.

## Status

Personal project under active development; interfaces and data sources may change.

## Author

Fernando Palero Molina — [fpalero.cc](https://fpalero.cc)
