# info-u762-fetch-get-planning

**Purpose:** Planning document for Module 4, Assignment 3 of INFO-U762 Interoperability (Fall 2026) — designing a client-side service that consumes a public REST API with Fetch GET requests.

## Contents

- `api-plan.md` — the full plan: API selection (Open-Meteo), Fetch GET request structure (base URL, path and query parameters, worked examples), expected responses, error handling, UI and state management, form handling, technology stack, and data/development flow diagrams.
- `data-sample.json` — simplified sample data for UI testing: three location records with the fields the planned app displays, in the shape of the Open-Meteo Forecast API response.

## Related artifacts (Module 4 series, same course)

- **Assignment 1 — REST-API-PUBLIC-FETCH:** https://github.com/RumleyM/REST-API-PUBLIC-FETCH — asynchronous Python client that fetches vehicle data from the public NHTSA API.
- **Assignment 2 — REST-PERSISTENT-DATA-API:** https://github.com/RumleyM/REST-PERSISTENT-DATA-API — Flask REST API that stores clinical records persistently (JSONL + SQLite).

## Notes

- The planned app, **WeatherFetch**, uses only the keyless Open-Meteo Forecast and Geocoding APIs, so no API keys or credentials are stored in this repository.
