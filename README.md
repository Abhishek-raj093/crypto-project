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

> **Crypto Tracker** is a modern, responsive cryptocurrency dashboard for exploring live market data in a clean, dark interface.

Built with **React 19**, **Vite 7**, and **CoinGecko's public API**, the application gives users a fast way to monitor the crypto market without requiring a backend, authentication, or API key.

### 🔍 What You Can Do

| Feature | Details |
| :--- | :--- |
| **Live Market Data** | Browse the top 100 cryptocurrencies refreshed every three seconds |
| **Smart Search** | Find coins instantly by name or ticker symbol |
| **Flexible Sorting** | Sort by rank, name, price, 24-hour change, or market cap |
| **Custom Views** | Switch seamlessly between grid and list layouts |
| **Coin Details** | Explore price, rank, market cap, volume, supply, and 24-hour range |
| **Price History** | View seven days of market movement in an interactive chart |

### 🧭 How It Works

The home page presents a searchable and sortable overview of the cryptocurrency market. Each coin card includes the coin icon, rank, USD price, 24-hour movement, market capitalization, and trading volume.

Selecting a card opens a dedicated detail page powered by **React Router**. The page combines full coin details from CoinGecko with seven days of historical USD prices rendered through **Recharts**, while shared formatting utilities keep prices and large market values easy to read.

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
