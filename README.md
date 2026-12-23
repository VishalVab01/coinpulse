# CoinPulse

A real-time cryptocurrency dashboard with live prices, streaming trades and interactive candlestick charts, built on the CoinGecko REST and WebSocket APIs.

![Next.js](https://img.shields.io/badge/Next.js_16-000000?logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React_19-20232A?logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS_4-06B6D4?logo=tailwindcss&logoColor=white)

## Features

- **Market dashboard:** Bitcoin price and chart, trending coins, and the top coin categories with market cap, volume and 24h change.
- **Coin directory:** a paginated table of coins ranked by market cap.
- **Live coin pages:** price, 24h change and recent on-chain trades, streamed over WebSocket.
- **Candlestick charts:** seven time ranges from one day to all-time, with live candles at 1-second or 1-minute intervals on coin pages.
- **Currency converter:** converts any coin amount into the fiat and crypto currencies CoinGecko supports.

## Tech stack

| Area | Tools |
| --- | --- |
| Framework | Next.js 16 (App Router), React 19 |
| Language | TypeScript |
| Styling | Tailwind CSS 4, shadcn/ui, Radix UI |
| Charts | TradingView Lightweight Charts |
| Data | CoinGecko REST API and WebSocket API |

## How it works

- **Server-side data fetching.** Pages are React Server Components that load data through one typed `fetcher`. Responses are cached and refreshed every 60 seconds, or every 5 minutes for trending coins.
- **Independent loading.** Each dashboard section has its own Suspense boundary and skeleton, so a slow or failed request doesn't block the rest of the page.
- **One WebSocket per coin page.** The `useCoinGeckoWebSocket` hook handles the connection, heartbeats and channel subscriptions for prices, trades and candles.
- **Live chart updates.** Streamed candles are merged into the historical series, so the chart updates without refetching.

## Getting started

You need Node.js 20.9 or later and a [CoinGecko API key](https://www.coingecko.com/en/api/pricing) on a paid plan, which the Pro API and WebSocket streams require.

```bash
git clone https://github.com/VishalVab01/coinpulse.git
cd coinpulse
npm install
```

Create a `.env` file in the project root:

```env
COINGECKO_BASE_URL=https://pro-api.coingecko.com/api/v3
COINGECKO_API_KEY=your_api_key

NEXT_PUBLIC_COINGECKO_WEBSOCKET_URL=wss://stream.coingecko.com/v1
NEXT_PUBLIC_COINGECKO_API_KEY=your_api_key
```

> **Note:** `NEXT_PUBLIC_` values are sent to the browser, so anyone visiting a public deployment can read that key. Route the WebSocket through a server-side proxy before deploying publicly.

Start the development server and open [http://localhost:3000](http://localhost:3000):

```bash
npm run dev
```

### Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start the development server |
| `npm run build` | Create a production build |
| `npm run start` | Serve the production build |
| `npm run lint` | Run ESLint |
| `npm run format` | Format the code with Prettier |

## Project structure

```text
app/                  Routes: dashboard, coin directory and coin pages
components/           Charts, tables, converter and layout
components/home/      Dashboard sections and loading skeletons
components/ui/        shadcn/ui primitives
hooks/                WebSocket hook
lib/                  API client and formatting helpers
constants.ts          Chart and time range settings
type.d.ts             Shared types
```

## Roadmap

- [ ] Coin search in the header
- [ ] Exchange listings on coin pages
- [ ] Server-side WebSocket proxy to keep the API key private
- [ ] Automated tests

## Acknowledgements

Based on the CoinPulse project by [JavaScript Mastery](https://github.com/adrianhajdin/coinpulse). Market data provided by [CoinGecko](https://www.coingecko.com).
