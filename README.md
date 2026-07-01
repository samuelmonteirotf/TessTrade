# TessTrade

**Status:** Corporate (TessTrade-Corp) | **Live Platform:** [tesstrade.com](https://tesstrade.com)
**Role:** Full-Stack & Architecture Engineer
*Source code withheld under corporate security policies.*

TessTrade is an algorithmic trading platform that combines social network features with a quantitative development environment and backtesting engine.

## Core Architecture & Metrics

* The backtesting engine and simulation workers are built in Rust to handle concurrent Monte Carlo simulations and high-throughput tick data processing.
* Indicator pipelines (Adaptive Oscillators, Session Probability Grids) are written in Python and executed in sandboxed environments, passing results to the Rust engine via FFI/RPC.
* The web interface is a modular workspace built with React, Vite, and Tailwind. It integrates Monaco Editor for script authoring and Three.js for hardware-accelerated data visualization.
* Authentication and session management are handled by Clerk, while TimescaleDB (PostgreSQL) manages structured time-series storage. Client state is controlled via Zustand and TanStack Query.

## System Topology

```mermaid
graph TD
    Client([Trader Workspace: React / Vite / Zustand])
    Editor[IDE & Charts: Monaco / Three.js / D3]
    Proxy[API Gateway: Traefik]
    RustAPI[Core API: Rust / Axum]
    PyWorker[Sandbox: Python]
    Auth([Clerk Auth])
    DB[(TimescaleDB)]
    Redis[(Redis PubSub)]
    
    Client --> Editor
    Client -->|HTTPS / WSS| Proxy
    Proxy --> RustAPI
    RustAPI -->|Compute| Redis
    RustAPI -->|RPC| PyWorker
    RustAPI -->|Reads/Writes| DB
    Client -->|Authentication| Auth
```

## Technology Stack

* **Frontend:** React 18, TypeScript, Vite, Tailwind
* **Visuals:** Shadcn UI, Three.js, Recharts, D3
* **State Management:** Zustand, TanStack Query
* **Backend:** Rust (Cargo, Axum)
* **Quantitative Scripts:** Python
* **Identity:** Clerk
* **Database:** TimescaleDB (PostgreSQL)
* **Infrastructure:** Docker, Turborepo, Makefile

## Technical Implementations

**In-Browser Algorithmic Development**
Users author custom indicator scripts in the browser via Monaco Editor. The payload is sent to a sandboxed Python worker that validates the logic and streams output back to the Rust execution engine for simulation.

**Concurrency in Simulations**
Running parallel algorithmic simulations required migrating the execution layer to Rust. The multithreaded architecture processes historical datasets across multiple cores, avoiding the single-thread limitations of Node.js or Python global interpreter locks.

**Client State Optimization**
The frontend utilizes a resizable grid layout for charts, editors, and order books. Zustand is implemented alongside atomic component design to prevent cascaded React re-renders during high-frequency data ticks, maintaining 60fps rendering performance.
