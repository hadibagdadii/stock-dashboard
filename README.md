# Stock Price Dashboard

This is a simple stock price dashboard built with **React**, **Tailwind CSS**, and the **Alpha Vantage** API.  The application fetches real‑time stock quotes for a list of symbols and displays them in a responsive table.  You can also search for additional symbols using the input field provided.

## Features

* Fetches stock data for a default set of popular tickers (AAPL, MSFT, GOOGL, AMZN, TSLA) when the page loads.
* Displays each stock’s symbol, price and daily percentage change in a clean, responsive table.
* Allows you to add more stocks by entering a ticker symbol in the search field.
* Shows a loading indicator while data is being fetched and reports errors if the API request fails.
* Uses the [Tailwind Play CDN](https://tailwindcss.com/docs/installation/play-cdn) for styling without any build tooling.

## Getting Started

This project is entirely client‑side and does not require any build step.  To run it locally, clone the repository and open `index.html` in your browser:

```sh
git clone <repo-url>
cd stock-dashboard
# open the file in your favourite browser
```

Alternatively, you can deploy the `index.html` file to any static hosting provider (e.g. Netlify, GitHub Pages, Vercel).  The project has no server‑side dependencies.

### API Key

The dashboard uses the **Alpha Vantage** “Global Quote” endpoint.  An API key is required for production use.  By default, the app uses the `demo` key provided by Alpha Vantage, which only returns data for IBM and is meant for testing purposes.  To fetch data for real stock symbols:

1. Sign up for a free API key at [Alpha Vantage](https://www.alphavantage.co/support/#api-key).
2. Open `index.html` and replace the value of `API_KEY` near the top of the `<script>` block with your own key.

```js
const API_KEY = 'YOUR_API_KEY_HERE';
```

Note that free keys are rate‑limited.  If you need real‑time data for many symbols, consider batching your requests or upgrading your plan.

## Deployment

Since the application is a single HTML file with inline scripts, deploying it is as simple as uploading `index.html` to your chosen hosting platform.  For example, on **Netlify** you can drag and drop the file into the “Deploy your site” area.  On **GitHub Pages**, enable Pages in the repository settings and select the branch that contains `index.html`.

## License

This project is provided as a demonstration and is licensed under the MIT License.