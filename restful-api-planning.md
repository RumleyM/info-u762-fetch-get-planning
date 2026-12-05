# Planning a RESTful API with Fetch GET

**Course:** INFO-U762 Interoperability — Module 4, Assignment 3
**Chosen Public API:** Open-Meteo Weather API

---

## 1. API Selection

I chose the **Open-Meteo Weather API** (https://open-meteo.com/). It is one of the APIs in the Weather section of the public-apis list on GitHub, which is the list this assignment points to when it says to consume one of the public APIs listed there.
**Why this API:**

- It is completely free and requires **no API key and no sign-up**, so there is no credential management to plan around, and no private key that could leak into a public GitHub repository.
- The documentation is clear and interactive: on the Open-Meteo site you can build a request by checking boxes for variables and it shows you the exact URL, so I could understand each endpoint before planning my own use of it.
- Weather is a topic everyone understands, which makes the form handling and display parts of the plan easier to design and to test with real users.
- It returns clean **JSON**, uses standard HTTP GET requests, and supports useful parameters: latitude, longitude, hourly and daily variables, temperature unit, timezone, and forecast days.
- It has companion APIs I can grow into later: a Geocoding API (turn a city name into coordinates) and an Archive API (historical weather). My plan uses the Geocoding API for city search and the Forecast API for weather data.

**What it offers (core data):**
- Current conditions: temperature, relative humidity, apparent temperature, precipitation, weather code, wind speed and direction
- Hourly forecast: temperature, precipitation probability, weather code, up to 16 days
- Daily forecast: maximum/minimum temperature, sunrise/sunset, precipitation sum, maximum precipitation probability
- Location data via Geocoding: name, country, admin region, latitude, longitude, timezone, population

**My planned application:** a small weather dashboard web app called **WeatherFetch**. The user types a city name in a form, the app resolves the city to coordinates, fetches the forecast, and renders current conditions, an hourly strip, and a 7-day outlook, with conditional styling (for example, rain warnings in blue, heat warnings in orange).
**REST principles:** my app follows REST. Each resource is identified by a unique URL, and the standard HTTP methods do the work — GET requests retrieve weather and location data, while POST requests will be used to submit information to the planned Python backend. Each request is stateless: it contains all the information needed to process it, without relying on any previous requests, so the server does not need to remember anything between calls.

## 2. Fetch GET Requests

### Base URL

All weather requests start from the Open-Meteo Forecast API base URL:

`https://api.open-meteo.com/v1/forecast`

The Geocoding API has its own base URL:

`https://geocoding-api.open-meteo.com/v1/search`

Both are plain HTTPS GET endpoints. No authentication header and no API key are required; the only header my client sets is the standard `Accept: application/json`, and responses come back with `Content-Type: application/json`.

**CORS, rate limits, and authentication:** Open-Meteo is built to be called from a browser. It returns the header `Access-Control-Allow-Origin: *`, so a Fetch call from my page is allowed to read the response — no proxy or server middleman is needed. There is no authentication: no key, no token, no sign-up. The free service is for non-commercial use and asks users to stay under 10,000 calls a day (and 600 calls a minute). One search in my app costs two calls, so normal use stays far below the limit.
### Endpoint anatomy: path and query parameters
Every request URL is built as **base URL + path + query string**:

- **Path parameters** select the resource. In `https://api.open-meteo.com/v1/forecast`, the path is `/v1/forecast`: the `v1` segment pins version 1 of the API, and `forecast` names the resource. On the Geocoding host, the same pattern gives `/v1/search`. Changing the path segment changes which endpoint answers.
- **Query parameters** customize the request. They follow the `?`, are written as `key=value`, and are joined with `&`. Open-Meteo is query-driven: coordinates, which variables to return, units, timezone, and how many days are all query parameters.
### Endpoint mapping

The endpoints this app uses, in one table:

| Endpoint | Method | Purpose |
| --- | --- | --- |
| `/v1/search` | GET | Retrieves city coordinates and location information. |
| `/v1/forecast` | GET | Retrieves current weather and forecast data. |
| `/api/favorites` | POST | Submits a favorite city to the planned Python Flask backend. |

### Example requests
**Example 1 — Geocoding (turn a city name into coordinates):**

`https://geocoding-api.open-meteo.com/v1/search?name=Spartanburg&count=5&language=en&format=json`

Returns up to 5 matching places; my client takes the first result's `latitude`, `longitude`, `name`, `admin1`, `country`, and `timezone`.

**Example 2 — Forecast (current conditions + 7-day outlook for Spartanburg, SC — latitude 35.03, longitude -81.95):**

`https://api.open-meteo.com/v1/forecast?latitude=35.03&longitude=-81.95&current=temperature_2m,relative_humidity_2m,apparent_temperature,precipitation,weather_code,wind_speed_10m&hourly=temperature_2m,precipitation_probability&daily=temperature_2m_max,temperature_2m_min,sunrise,sunset,precipitation_probability_max&temperature_unit=fahrenheit&timezone=America%2FNew_York&forecast_days=7`

## 3. Fetch Response

A successful call returns:

- **HTTP status:** `200 OK`
- **Headers:** `Content-Type: application/json; charset=utf-8`, plus cache headers. My client checks `response.ok` and reads `response.status` before it parses anything.
- **Body:** a JSON object. The client calls `response.json()` and works with the parsed object; it never parses raw text by hand.
### JSON structure (trimmed example of the Example 2 response)

```json
{
  "latitude": 35.03,
  "longitude": -81.95,
  "timezone": "America/New_York",
  "current": {
    "time": "2026-11-12T14:00",
    "temperature_2m": 57.1,
    "relative_humidity_2m": 62,
    "apparent_temperature": 55.4,
    "precipitation": 0.0,
    "weather_code": 3,
    "wind_speed_10m": 8.2
  },
  "daily": {
    "time": ["2026-11-12", "2026-11-13"],
    "temperature_2m_max": [64.2, 66.0],
    "temperature_2m_min": [45.9, 47.3]
  }
}
```

**Entities and core fields my UI consumes:**

- **Location** (from Geocoding): `name`, `admin1`, `country`, `latitude`, `longitude`, `timezone`
- **Current conditions**: `current.temperature_2m`, `current.relative_humidity_2m`, `current.apparent_temperature`, `current.precipitation`, `current.weather_code`, `current.wind_speed_10m`, with units taken from `current_units`
- **Hourly series**: parallel arrays `hourly.time[]`, `hourly.temperature_2m[]`, `hourly.precipitation_probability[]` — the same index is the same hour
- **Daily series**: parallel arrays `daily.time[]`, `daily.temperature_2m_max[]`, `daily.temperature_2m_min[]`, `daily.sunrise[]`, `daily.sunset[]`, `daily.precipitation_probability_max[]`

**How much comes back per request:** the Geocoding call returns up to 5 matching places (`count=5`), and my client uses the first one. The Forecast call returns one location object per request: the current conditions, the hourly series, and 7 daily records (`forecast_days=7`). A simplified sample for UI testing — three location records carrying the fields listed above — is saved in this repository as `data-sample.json`. It keeps the fields my UI displays and leaves out the full hourly and daily arrays.
## 4. Error Handling

The client wraps every Fetch call in `try/catch` and plans for these cases:

- **Network failure** (no connection, DNS failure): Fetch rejects the promise. The UI shows "Could not reach the weather service — check your connection and try again" with a Retry button.
- **HTTP 400** (bad parameters, e.g. latitude outside -90..90): Open-Meteo returns a JSON error body, `{ "error": true, "reason": "..." }`. The client reads `reason`, shows it to the user, and logs the full request URL for debugging.
- **HTTP 404 / 5xx** (endpoint moved or service down): show a generic "Weather service unavailable" message; never render a broken, half-empty dashboard.
- **Empty Geocoding results** (unknown city): the response has no `results` array. The UI says "Place not found — check the spelling" and does not fire the forecast call.
- **Unexpected JSON shape** (missing `current`, or arrays of different lengths): the render functions validate fields first and fall back to a "Data unavailable for this place" state instead of crashing.
- **Loading state:** while either call is in flight the button disables and a spinner shows, so a slow response never looks like a frozen page.
## 5. UI, State Management, and Technology Stack

**Technology stack (planned):**

- **HTML5** for the page structure and the search form
- **CSS3** for layout and the conditional styling rules (rain = blue accent, heat = orange accent), with a mobile-first responsive layout
- **Vanilla JavaScript (ES6)** with the built-in **Fetch API** — no framework and no build step, so the page runs from any static host; async/await for the two calls
- **Open-Meteo Forecast + Geocoding APIs** as the only backend dependency
- Developed and tested locally, version-controlled in this GitHub repository
- **Testing:** each call is built and checked in the browser console first, the response is compared against `data-sample.json` to confirm the field names, and then the live API is tested end to end with a known city, an unknown city, and the network off (the development flow in Section 7).

**UI plan (single page):**

1. Header: app name (WeatherFetch) and a one-line description
2. Search form: a labeled text input for the city, a units toggle (Fahrenheit/Celsius), and a Search button
3. Results area with three components: a current-conditions card, an hourly strip (next 24 hours), and a 7-day outlook table
4. A dedicated message area for loading, empty, and error states — errors never replace the whole page

**State management:** one plain state object, `state = { query, location, forecast, status, error }`, where `status` moves `idle -> loading -> success | error`. The render function reads only from state, so the UI is always a function of the last completed step; a new search resets `forecast` and `error` before fetching.
## 6. Planned Form Handling

WeatherFetch has one form: the city search form at the top of the page.

- **Fields:** a text input for the city name (required) and a units toggle (Fahrenheit / Celsius). Those are the only two inputs; everything else on the page is display.
- **How a submission is processed:** the form does not reload the page. JavaScript intercepts the submit, reads the two field values, and runs the two Fetch GET calls from Section 2 — first Geocoding, then Forecast — and renders the results. Open-Meteo is read-only, so this form sends GET requests only; nothing is posted to the API. In the later Flask version of this app, a second form (saving a favorite city) will POST to my own Flask server instead, and the server will check the values again on its side before saving them.
- **Validation, before anything is sent:** the city name is trimmed. If it is empty, the form does not fetch, and the message area says "Type a city name first." If Geocoding returns no match, that is treated as a validation failure too — "Place not found — check the spelling" — and the Forecast call is never made.
- **Success and error responses:** on success, the results area fills in and a short line confirms what is being shown ("Showing weather for Spartanburg, South Carolina"). On any error, the message area shows the error from Section 4, the form keeps what the user typed, and the user can fix it and submit again.

### The favorite-city form (planned Flask version)

The favorite city form will validate that the city name is not empty and that the selected temperature unit is either Fahrenheit or Celsius. JavaScript will convert the validated form values into a JSON payload using `JSON.stringify()`.

Example JSON payload:

```json
{
  "city": "Spartanburg",
  "latitude": 35.03,
  "longitude": -81.95,
  "temperature_unit": "fahrenheit"
}
```

The payload will be submitted to `/api/favorites` using a POST request with the `Content-Type: application/json` header. The planned Python Flask backend will return `201 Created` for a successful submission or `400 Bad Request` for invalid data. I do not need to build this backend for this assignment — only to outline how it will work.

## 7. Data Flow and Development Plan

**Data flow (one search):**

```
User types a city and clicks Search
        |
        v
[1] Build Geocoding URL (name = query) --> GET /v1/search
        |
        v
[2] Read results[0]: latitude, longitude, timezone
        |
        v
[3] Build Forecast URL (coordinates + variables) --> GET /v1/forecast
        |
        v
[4] Check response.ok, parse JSON, validate fields
        |
        v
[5] Update state, render current card, hourly strip, 7-day table
        |
        +--> any failure at a step -> error message area (Section 4)
```
**Development flow:**

1. Explore the API in the browser with the Open-Meteo documentation page until the exact URLs return the fields I want.
2. Save the two working example URLs (Section 2) as constants in the code.
3. Build the static page skeleton (form + empty result containers).
4. Implement the Geocoding call, then the Forecast call, testing each in the browser console.
5. Add rendering, then the error and loading states.
6. Test with a known city (Spartanburg), an unknown city, and the network off; fix what breaks.
7. Commit in small steps to this repository with clear messages.
8. After development and testing, deploy the client-side application using GitHub Pages, and test the deployed application to confirm that the API requests, form validation, dynamic rendering, and error handling work correctly.

**Security note:** this plan uses only keyless public endpoints, so there are no credentials to store or leak. If a future version adds a keyed API, the key would live in a server-side proxy or an environment variable — never in this public repository or in browser code.
