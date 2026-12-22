# Investment Wallet

A web application for tracking an investment portfolio. Manage assets and platforms, view market prices and deposits, and customize the app's appearance and currency.

## Features

- Sign up and log in with Firebase Authentication.
- Manage assets, platforms, and deposits; user data is stored in Cloud Firestore.
- View cryptocurrency prices from CoinGecko and exchange rates from ExchangeRate-API.
- Filter and sort assets, view portfolio summaries, and browse a market price list.
- Customize the theme, language, and currency.
- Route-level error handling and loading states.

## Tech stack

| Area | Technologies |
| --- | --- |
| UI | React 19, TypeScript |
| Build tool and development server | Vite 8 |
| Routing | React Router 7 (routes with loaders and actions) |
| Application state | Redux Toolkit, TanStack Query |
| Styling | Tailwind CSS 4 |
| Services | Firebase Authentication, Cloud Firestore, CoinGecko API, ExchangeRate-API |
| Testing | Vitest, React Testing Library, Cypress |
| Deployment | Vercel (Vite app and serverless function) |

## Architecture

The project is a single-page frontend application. `src/main.tsx` mounts React and provides the Redux store, while `src/App.tsx` configures TanStack Query and the router. Main screens are loaded on demand.

```mermaid
flowchart TD
    Entry["main.tsx"] --> App["App.tsx"]
    App --> Router["React Router"]
    App --> State["Redux Toolkit + TanStack Query"]
    Router --> Pages["Screens in src/pages"]
    Pages --> Components["Shared components"]
    Pages --> Services["API and Firebase services"]
    Services --> Firestore["Cloud Firestore"]
    Services --> Auth["Firebase Authentication"]
    Services --> Prices["Price data"]
    Prices --> Direct["CoinGecko (development)"]
    Prices --> Function["/api/markets (Vercel)"]
    Function --> CoinGecko["CoinGecko API"]
    Services --> Exchange["ExchangeRate-API"]
```

- **`src/pages`** contains the app screens. Route-related `loader` and `action` files fetch data and handle forms and portfolio updates.
- **`src/components`** contains shared UI elements, the app layout, navigation, tables, and modals.
- **`src/services`** integrates the app with Firebase and external APIs; **`src/hooks`** provides shared UI and data-fetching logic.
- **`src/store`** holds global theme, language, and currency settings using Redux Toolkit. TanStack Query manages selected queries and their cache.
- **`api/markets.js`** is a Vercel function that fetches CoinGecko prices using a server-side API key. In Vite development mode, the app can instead fetch prices directly from CoinGecko.

## Run locally

### Requirements

- Node.js `^20.19.0` or `>=22.12.0` (required by Vite 8).
- npm.
- Access to a configured Firebase project with Firebase Authentication and Cloud Firestore enabled.

### Install and start

```bash
npm ci
npm run dev
```

Vite prints the local server URL in the terminal (by default, `http://localhost:5173`).

Firebase is currently configured in `src/services/firebase/config.ts`. Firebase environment variables are not required in a `.env` file.

### Cryptocurrency prices during development

To fetch prices directly from CoinGecko when using the standard Vite server, create a `.env.local` file in the project root and add a demo API key:

```dotenv
VITE_COINGECKO_API_KEY=your_coingecko_api_key
```

You can use `.env.example` as a starting point. `.env.local` is ignored by Git. Without this key, other parts of the app can still work, but price data requires the `/api/markets` endpoint, which is available after deployment to Vercel.

### Environment variables

| Variable | Where | Purpose |
| --- | --- | --- |
| `VITE_COINGECKO_API_KEY` | Local development with Vite | Optional key for direct browser requests to CoinGecko; used only in development mode. |
| `COINGECKO_API_KEY` | Vercel environment | Required server-side key used by the `api/markets.js` function. Do not expose it through a `VITE_*` variable. |

Exchange rates are fetched from the public ExchangeRate-API endpoint and do not require an environment variable.

## Commands

| Command | Description |
| --- | --- |
| `npm run dev` | Starts the Vite development server. |
| `npm run build` | Runs the TypeScript checks and creates a production build in `dist/`. |
| `npm run preview` | Serves the production build locally. |
| `npm run lint` | Runs ESLint. |
| `npm test` | Runs Vitest unit and component tests. |
| `npm run test:watch` | Runs Vitest in watch mode. |
| `npm run test:coverage` | Runs Vitest with a coverage report. |
| `npm run cypress:open` | Opens the interactive Cypress runner. |
| `npm run cypress:run` | Runs Cypress end-to-end tests headlessly. |

Cypress tests expect the app at `http://localhost:5173`. Start `npm run dev` in a separate terminal before running `npm run cypress:run`.

## Deploy to Vercel

1. Import the repository into Vercel.
2. Set the `COINGECKO_API_KEY` environment variable in the project settings.
3. Deploy the project. Vercel will build the Vite app and serve the price endpoint from `api/markets.js`.

In production, the CoinGecko key stays on the server. The function caches responses for 60 seconds and may serve stale data while revalidating.
