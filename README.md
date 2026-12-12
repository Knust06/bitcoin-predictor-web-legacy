# Bitcoin Price Predictor — Legacy Web Client

Personal and academic web client built with HTML, CSS, and JavaScript for an experimental FastAPI Bitcoin price API.

You can explore the interface without a backend. The original hosted API is offline, so price lookups and predictions require a compatible API.

This repository preserves the original frontend as a record of the project's evolution. The current Next.js and TypeScript client is available at [`Knust06/bitcoin-predictor-web`](https://github.com/Knust06/bitcoin-predictor-web).

## Features

- Query historical prices by asset symbol and date range
- Copy historical price series returned by the API
- Send price series to the experimental prediction endpoint
- Switch between light and dark themes
- Run as a responsive static page with no build step

## Technologies

- HTML5
- CSS3
- JavaScript
- Fetch API
- External FastAPI backend

## Running locally

Open `index.html` directly in a browser or start a local static server:

```bash
python -m http.server 8080
```

Then visit `http://localhost:8080`. The optional `npm run dev` and `npm start` commands serve the same files on loopback port 3000. The legacy client has no npm package dependencies.

## API configuration

The backend URL is defined in `script.js`:

```javascript
const apiUrl = "https://bitcoinpreviewer.up.railway.app";
```

> This hosted API is no longer online.

Change this value to use a different API instance. The client consumes:

- `GET /get-prices`
- `POST /predict-bitcoin`

## Project scope

This is a personal and academic project. It is retained as the legacy implementation and is not production software.

## Financial disclaimer

The model and its predictions are experimental and do not constitute financial advice. Cryptocurrency markets are volatile, and simulated or past results do not guarantee future performance.

## Author

[Lucas Knust](https://www.linkedin.com/in/lucas-knust/)
