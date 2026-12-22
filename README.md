# Weather Checker

A lightweight weather app built with vanilla JavaScript. It shows current conditions for your location
(using the browser's Geolocation API) or for any city you search, powered by the
[OpenWeather Current Weather API](https://openweathermap.org/current).

## Features

- **Your weather:** asks once for location access, then remembers your coordinates for the session
- **City search:** look up current weather for any city
- **At a glance:** temperature, conditions with icon, wind speed, humidity and cloud cover, plus the country flag
- **Loading and error states** for a smooth experience

## Tech stack

HTML5 · CSS3 · JavaScript (ES6+) · OpenWeather API · Geolocation API · Session Storage

## Run locally

No build step is needed.

```bash
git clone https://github.com/PagarwaL003/Weather-Checker.git
cd Weather-Checker
python -m http.server 8000
```

Then open http://localhost:8000. Geolocation works on `localhost` and on HTTPS sites.

To use your own key, create a free API key at [openweathermap.org](https://home.openweathermap.org/api_keys)
and set `API_key` at the top of `script.js`.

## Project structure

```text
Weather-Checker/
├── index.html   # Layout: tabs, location prompt, search form, weather card
├── styles.css   # Styling
├── script.js    # Tab switching, geolocation, API calls and rendering
└── assets/      # Loading animation
```
