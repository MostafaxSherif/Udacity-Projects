# Weather Journal | Web APIs & Asynchronous Applications

An Express and browser JavaScript course project that combines weather data with user-entered journal information and updates the page asynchronously.

## Stack

Node.js, Express, CORS, body-parser, HTML/CSS and the OpenWeather API.

## Run locally

Work inside this project directory:

```bash
npm install
npm start
```

Open `http://localhost:8000`. The server serves the `website/` directory.

## Configuration

The weather lookup is configured in `website/main.js` using `API_KEY` and the OpenWeather endpoint. Establish an appropriate development API credential without committing private values. Browser-delivered values are visible to visitors; a server-side integration is needed for any secret credential.

## Application flow

- The browser collects the lookup and journal input.
- Weather data is retrieved from the external API.
- `POST /addWeatherData` sends a record to the Express application.
- `GET /all` returns the current application data for UI updates.

## Source map

- `server.js` — Express setup, in-memory data and API routes.
- `website/index.html` — interface.
- `website/main.js` — requests and UI updates.
- `website/style.css` — styles.

## Current scope & credits

Data is kept by the running process, not a configured persistent database. External API availability and credentials are prerequisites. The `test` script is a placeholder that exits with an error.

Part of the [Udacity collection](../README.md). Existing package author metadata credits Manpreet Singh; retain course/starter attribution.
