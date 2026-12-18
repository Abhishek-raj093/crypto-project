# 🚀 Crypto Tracker

<p align="center">
<img src="public/Hero.png" alt="Crypto Tracker screenshot" />
</p>

<div align="center">

  <img src="https://img.shields.io/badge/-Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white" alt="Vite" />
  <img src="https://img.shields.io/badge/-React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" alt="React" />
  <img src="https://img.shields.io/badge/-React_Router-CA4245?style=for-the-badge&logo=reactrouter&logoColor=white" alt="React Router" />
  <img src="https://img.shields.io/badge/-JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript" />
  <img src="https://img.shields.io/badge/-CSS-1572B6?style=for-the-badge&logo=css&logoColor=white" alt="CSS" />
  <img src="https://img.shields.io/badge/-ESLint-4B32C3?style=for-the-badge&logo=eslint&logoColor=white" alt="ESLint" />

</div>

---

## 📖 Overview

Crypto Tracker is a responsive, browser-based cryptocurrency dashboard built with React and Vite. It displays live market data from the CoinGecko API and provides a simple, polished interface for exploring the largest cryptocurrencies.

Users can browse the top 100 coins by market capitalization, search by coin name or symbol, sort results by rank or market data, and switch between grid and list layouts. Selecting a coin opens a dedicated detail page with current price, 24-hour range, market statistics, and a seven-day price chart.

The project runs entirely on the client and does not require a backend or API key. Market data is loaded from CoinGecko's public API and refreshed every three seconds on the home page.

## ✨ Features

- Browse the top 100 cryptocurrencies
- Search by coin name or symbol
- Sort by rank, name, price, 24-hour change, or market cap
- Switch between grid and list layouts
- View detailed information for each coin
- Explore a seven-day price chart
- Review market cap, volume, supply, high, and low values
- Responsive dark interface

## 🛠️ Tech Stack

- React 19
- React Router 7
- Vite 7
- Recharts
- CoinGecko API
- CSS
- ESLint

## 🚀 Getting Started

### 📋 Prerequisites

- Node.js 20 or newer
- npm

### 📦 Installation

```bash
npm install
```

### ▶️ Run the Development Server

```bash
npm run dev
```

Open the local URL printed by Vite, usually `http://localhost:5173`.

### 🏗️ Build for Production

```bash
npm run build
```

The production files are generated in the `dist` directory.

### 👀 Preview the Production Build

```bash
npm run preview
```

### 🧹 Run Lint Checks

```bash
npm run lint
```

## 🔗 Available Routes

| Route | Description |
| --- | --- |
| `/` | Displays the cryptocurrency market overview |
| `/coin/:id` | Displays detailed market data for a selected coin |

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

## 🌐 API Information

The app uses the public CoinGecko API endpoints:

- `/coins/markets`
- `/coins/{id}`
- `/coins/{id}/market_chart`

No API key or environment variables are required. CoinGecko public API rate limits and availability may affect live updates.

## 📝 Development Notes

- Market data is fetched from CoinGecko and refreshed every three seconds on the home page.
- Search and sorting are handled in the browser.
- React Router provides navigation between the market overview and coin detail views.
- Recharts renders the seven-day price history on the detail page.
- Currency and large-number formatting are centralized in `src/utils/formatter.js`.

## 📄 License

No license has been specified for this project.
