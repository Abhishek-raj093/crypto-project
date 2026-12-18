# 🚀 Crypto Tracker

A responsive React cryptocurrency dashboard that displays live market data from the CoinGecko API. Browse the top cryptocurrencies, search and sort results, switch between grid and list views, and open a coin page for detailed market information and a seven-day price chart.

![Crypto Tracker preview](public/Hero.png)

## ✨ Features

- Live cryptocurrency prices and 24-hour change data
- Search by coin name or symbol
- Sort by rank, name, price, 24-hour change, or market cap
- Grid and list layouts
- Individual coin detail pages
- Seven-day price chart with Recharts
- Market cap, trading volume, supply, high, and low information
- Responsive dark interface

## 🛠️ Tech Stack

- React 19
- Vite 7
- React Router
- Recharts
- CoinGecko API
- Vanilla CSS

## 🚀 Getting Started

### 📋 Prerequisites

- Node.js 20 or newer
- npm

### 📦 Installation

```bash
npm install
```

### ▶️ Run Locally

```bash
npm run dev
```

Open the local URL printed by Vite, usually `http://localhost:5173`.

## 🧰 Available Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start the Vite development server |
| `npm run build` | Create a production build in `dist` |
| `npm run preview` | Preview the production build locally |
| `npm run lint` | Run ESLint |

## 📁 Project Structure

```text
crypto-project/
├── public/
│   └── Hero.png
├── src/
│   ├── api/
│   │   └── coinGecko.js
│   ├── components/
│   │   └── CryptoCard.jsx
│   ├── pages/
│   │   ├── Home.jsx
│   │   └── CoinDetail.jsx
│   ├── utils/
│   │   └── formatter.js
│   ├── App.jsx
│   ├── index.css
│   └── main.jsx
├── package.json
└── vite.config.js
```

## ⚙️ How It Works

The home page requests the 100 largest coins by market cap from CoinGecko and refreshes the data every three seconds. Search and sorting are handled in the browser.

Selecting a cryptocurrency opens `/coin/:id`, where the app fetches detailed coin data and seven days of market-chart prices.

## 🌐 API Information

This project uses the public, unauthenticated CoinGecko API endpoints:

- `/coins/markets`
- `/coins/{id}`
- `/coins/{id}/market_chart`

No API key or environment variables are required. CoinGecko public API rate limits and availability may affect live updates.

## 📄 License

No license has been specified for this project.
