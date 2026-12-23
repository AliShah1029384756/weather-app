# Weather App

A browser-based current-weather lookup application built with HTML, CSS and vanilla JavaScript. It retrieves current conditions for a searched city from the OpenWeatherMap Current Weather API and displays temperature, weather description, humidity, wind speed and visibility.

**Project type:** Frontend web application with external API integration  
**Domain:** Weather information / API learning project  
**Repository:** [AliShah1029384756/weather-app](https://github.com/AliShah1029384756/weather-app)  
**Live preview:** [Open Weather App](https://htmlpreview.github.io/?https://github.com/AliShah1029384756/weather-app/blob/main/index.html)

---

## 1. Overview

The user enters a city name and requests its current weather. The app sends an asynchronous HTTP request to OpenWeatherMap, handles common API/network errors, and renders the returned data in a weather card.

The project demonstrates browser-side API integration and asynchronous JavaScript. It is a current-conditions lookup, not a multi-day forecasting service.

## 2. Implemented Features

Verified in `index.html`, `app.js` and `style.css`:

- Search weather by city name.
- Submit search using the Search button or Enter key.
- OpenWeatherMap current-weather endpoint.
- Temperature initially displayed in Celsius.
- Celsius/Fahrenheit toggle for the main temperature value.
- Weather icon selected from the API condition icon code using an emoji map.
- City name and country code.
- Weather description.
- Feels-like temperature.
- Humidity percentage.
- Wind speed in metres per second.
- Visibility converted from metres to kilometres, with an N/A fallback.
- Error messages for missing API key, city not found, invalid API key, other HTTP failures and network errors.
- Weather card hidden when an error is displayed.
- Animated weather-card entrance.
- Responsive outer hero layout with a 900px breakpoint.

## 3. Technology and Tools

| Area | Technology | Evidence / role |
|---|---|---|
| Structure | HTML5 | Search controls, weather card and data fields in `index.html`. |
| Styling | CSS3 | `style.css` plus embedded page-level styles in `index.html`. |
| Application logic | Vanilla JavaScript | `app.js` handles API requests, rendering and unit toggle state. |
| HTTP / async | Fetch API, async/await | Calls the current-weather endpoint and processes JSON. |
| Weather data | OpenWeatherMap Current Weather API | `https://api.openweathermap.org/data/2.5/weather`. |
| Typography | Google Fonts (Syne, Inter) | External font stylesheet in `index.html`. |
| Preview | HTML Preview URL | README link; not proof of a separately deployed production service. |

No framework, backend, database, authentication, package manifest, build system, automated test suite or CI/CD configuration was found. The API key is currently an empty string in the committed `app.js`; a user must configure their own key for successful live API requests. No IDE/editor is identified.

## 4. API Integration and Data Flow

The application sends a GET request with:
- `q`: city name, URL-encoded.
- `appid`: user-supplied OpenWeatherMap API key.
- `units=metric`: requests temperature in Celsius and metric weather values.

The response is read as JSON and the app uses these fields:

| Response field | Display |
|---|---|
| `name` | City |
| `sys.country` | Country code |
| `weather[0].icon` | Weather icon mapping |
| `weather[0].description` | Condition description |
| `main.temp` | Main temperature |
| `main.feels_like` | Feels-like temperature |
| `main.humidity` | Humidity |
| `wind.speed` | Wind speed |
| `visibility` | Visibility in kilometres |

The API response is not stored. The Celsius temperature is kept in memory so the main temperature can be converted locally to Fahrenheit without another request.

## 5. Temperature and Unit Behavior

- The API request uses metric units.
- The main temperature starts in Celsius.
- Fahrenheit conversion uses `C × 9/5 + 32` and rounds to a whole number.
- The unit toggle changes the main temperature display only.

**Important limitation:** the feels-like value remains displayed in Celsius even when the main temperature is switched to Fahrenheit. Wind speed remains in m/s. The interface is therefore not a complete global unit-system toggle.

## 6. Repository Structure

```text
weather-app/
├── index.html   # Page structure, search and weather data fields
├── style.css    # Search controls, weather card, details and error styling
├── app.js       # API key, fetch flow, response rendering and unit toggle
└── README.md    # Project documentation
```

## 7. Setup and Run Locally

1. Clone or download the repository.
2. Create an OpenWeatherMap API key through [OpenWeatherMap](https://openweathermap.org/api).
3. Open `app.js` and replace the empty `API_KEY` value with your own key.
4. Open `index.html` in a modern browser.
5. Search for a city.

No package installation or build step is required. A working internet connection and valid API key are required for weather lookups.

### API key safety

This is a static frontend application. A key embedded in browser JavaScript is visible to visitors and must not be treated as a secret. Do not commit a personal key to a public repository. For a public production deployment, route requests through a backend/serverless function that protects credentials, or use an API arrangement designed for public client-side use with appropriate restrictions and quotas.

## 8. Error Handling

The source explicitly handles:

- Missing API key (before making a request).
- HTTP 404: city not found.
- HTTP 401: invalid API key.
- Other non-success HTTP responses: generic error.
- Fetch/network exceptions: connection error.

An empty city input currently returns silently without showing validation feedback. The app does not provide a loading indicator, request cancellation or stale-response protection.

## 9. Quality Observations and Limitations

Static source-review findings; runtime behavior has not been reproduced:

1. **API key requirement:** the committed key is blank, so the live weather lookup cannot succeed until a valid key is supplied.
2. **Public credential exposure:** putting a real key in client-side JavaScript exposes it to every visitor. Public commits should never contain a personal unrestricted key.
3. **Metric/imperial inconsistency:** only the main temperature changes to Fahrenheit; feels-like remains Celsius and wind stays m/s.
4. **API notice visibility:** the setup notice is not hidden by the current success-rendering path, so it can remain visible after a valid key is configured and weather loads.
5. **No loading state:** users receive no explicit progress indication while the API request is pending.
6. **Request race condition:** overlapping city searches are not cancelled or sequenced; a slower earlier response could overwrite a later search result.
7. **Input validation:** blank input is silently ignored; there is no explicit validation message.
8. **Limited data scope:** current conditions only; no forecast, hourly view, saved locations, geolocation or recent-search history.
9. **No automated tests:** API response mapping, conversion, error handling and concurrent requests are not covered by a test suite.
10. **Mobile/accessibility QA pending:** responsive layout and touch controls have not been verified on physical devices; form semantics, labels and live announcement of result/error changes need review.

## 10. Verification Status

**Review performed:** Static inspection of `index.html`, `app.js` and `style.css`.

No live API, browser, mobile, accessibility or cross-browser test run is claimed.

Recommended manual checks:

- Configure a valid key locally and search for a known city.
- Test an invalid city and invalid API key.
- Test offline/network failure.
- Compare Celsius and Fahrenheit conversion against a trusted calculator.
- Verify all displayed units, including feels-like temperature and wind.
- Search rapidly for two different cities to test stale-response handling.
- Test empty input, narrow screens and keyboard/screen-reader interaction.
- Confirm no API key is present in public commits or deployed source.

## 11. Learning Outcomes

This project demonstrates practice with:

- Calling a third-party REST endpoint from browser JavaScript.
- Building query strings and URL-encoding user input.
- Using Fetch API with async/await.
- Handling HTTP status codes and network exceptions.
- Reading JSON response objects.
- Rendering API data into the DOM.
- Converting temperature units.
- Managing UI states for success and error outcomes.

## 12. Potential Improvements

Recommendations, not current features:

1. Protect API credentials behind a small backend/serverless proxy or use a suitable restricted client-side key arrangement.
2. Add a loading state and disable/re-enable the search action appropriately.
3. Cancel or sequence requests to prevent stale results.
4. Add explicit empty-input validation and accessible error announcements.
5. Make unit selection consistent for feels-like temperature and wind speed.
6. Hide the API setup notice after successful configuration or remove it from the success state.
7. Add forecast support only after defining the required API plan and data source.
8. Add automated tests for conversions, response rendering and failure cases.

## 13. Ownership and Credits

The repository is maintained under the GitHub account `AliShah1029384756`. Weather data is requested from OpenWeatherMap. The inspected repository does not identify other third-party code credits or include a license file. Do not assume unrestricted reuse permissions without a confirmed license.

---

*Documentation reflects the source files inspected at the time of update. Re-check implementation details when the application changes.*
