# TessTrade

**Live:** [tesstrade.com](https://tesstrade.com) · **Role:** CTO & co-founder · Source code is private.

TessTrade is a trading analysis platform: charting, strategy scripting, backtesting, parameter optimization and Monte Carlo simulation, with order execution through MetaTrader 5.

## Architecture

- **Rust backend (Cargo workspace, Axum, Tokio):** API server, WebSocket gateway and dedicated workers for backtesting, optimization and Monte Carlo, coordinated through a Redis queue.
- **Strategy execution:** user strategies written in Python run inside the Rust engine through PyO3, with parity tests against the reference kernel.
- **Market data:** ingestion from B3 (brapi), Binance and broker feeds into TimescaleDB.
- **MetaTrader 5 bridge:** FastAPI service plus an RPC layer that runs MetaTrader 5 under Wine, and an Expert Advisor that executes orders on the user's own terminal.
- **Web app:** React, TypeScript and Vite, with Monaco Editor for scripting, Three.js visualizations, Zustand and TanStack Query. Installable as a PWA.
- **Infrastructure:** Docker Compose on a Linux VPS, Nginx, Cloudflare Workers for edge SEO rendering, deploys from GitHub.

## Topology

```mermaid
graph TD
    Web([Web app: React / Vite / Monaco])
    Edge[Cloudflare + Nginx]
    API[API server: Rust / Axum]
    WS[WebSocket gateway: Rust]
    Queue[(Redis queue)]
    Workers[Workers: backtest / optimization / Monte Carlo]
    Py[Python strategies via PyO3]
    DB[(TimescaleDB)]
    Bridge[MT5 bridge: FastAPI + Wine RPC]
    EA([Expert Advisor on user's MT5])

    Web -->|HTTPS / WSS| Edge
    Edge --> API
    Edge --> WS
    API --> Queue
    Queue --> Workers
    Workers --> Py
    API --> DB
    Workers --> DB
    API --> Bridge
    Bridge --> EA
```

## Stack

- **Backend:** Rust, Axum, Tokio, SQLx, PyO3
- **Data:** TimescaleDB (PostgreSQL), Redis
- **Frontend:** React, TypeScript, Vite, Monaco Editor, Three.js, Zustand, TanStack Query
- **Integrations:** MetaTrader 5, brapi (B3), Binance
- **Infrastructure:** Docker, Nginx, Cloudflare, Linux
