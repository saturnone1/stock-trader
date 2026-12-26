# StockTrader

[한국어](README.ko.md) · **English**

> Strategy research, backtesting and automated trading app: a .NET 10 JSON API with background workers, plus a Svelte desktop/web UI.

![.NET](https://img.shields.io/badge/.NET-10-512BD4)
![Svelte](https://img.shields.io/badge/UI-Svelte%205-FF3E00)
![Tauri](https://img.shields.io/badge/desktop-Tauri%202-24C8DB)
![Storage](https://img.shields.io/badge/storage-SQLite-003B57)
![Deploy](https://img.shields.io/badge/deploy-Docker%20%7C%20k3s-2496ED)

## Highlights

- **One strategy semantics** — preview, backtest and live execution compile the same `StrategyDocument` (`Application/Strategies`), so results are comparable.
- **Conservative simulation** — completed-bar strategies cannot read future bars, ambiguous intrabar order resolves to the conservative fill, and costs hit equity when the fill happens (see `AGENTS.md`).
- **Pattern and indicator catalogs** — built-in detectors (breakout, gap-up pullback, cumulative RSI2, index-regime filter, …) plus custom strategy detectors.
- **Multiple adapters** — Alpaca, Kiwoom, Korea Investment and LS Securities broker services; market data adapters include Alpaca and Yahoo.
- **ML helpers** — ML.NET based services (`Services/ML`, `regime_labels.json`) for market-regime work.
- **API-driven UI** — the Svelte app in `desktop-app/` is the only UI; shared catalogs come from API metadata, not copies.

## Architecture

```mermaid
flowchart LR
  UI[desktop-app<br/>Svelte + Tauri] -->|JSON API| API[Api / BackgroundServices]
  API --> APP[Application<br/>preview · backtest · optimize · scan · orders]
  APP --> ENG[Domain + Engine<br/>indicators · rules · fills · metrics]
  INF[Infrastructure<br/>SQLite · brokers · data feeds · notifications] --> ENG
  APP --> INF
```

Dependencies point inward (`Api/BackgroundServices → Application → Engine/Domain ← Infrastructure`). Details and decisions: [`docs/architecture/`](docs/architecture/README.md).

## Quick start

```bash
# backend + tests
dotnet build StockTrader.csproj
dotnet test tests/StockTrader.Tests/StockTrader.Tests.csproj

# UI
cd desktop-app && npm ci && npm test && npm run build

# local containers
docker compose up --build
```

API health check: `/api/health`. Broker credentials come only from .NET user secrets, environment variables or Kubernetes Secrets — never commit them (see [`SECURITY.md`](SECURITY.md)).

Production on k3s: `scripts/deploy-k3s.sh [release-tag]` with the data directory and host name passed as environment variables; see [`DEPLOYMENT_GUIDE.md`](DEPLOYMENT_GUIDE.md) and `k8s/secret.example.yaml`. Desktop notes: [`DESKTOP_APP_README.md`](DESKTOP_APP_README.md).

## Requirements

- .NET SDK 10 (`net10.0`), Node.js and npm for `desktop-app/`
- Docker (optional) / k3s (production)
- Broker or data-provider accounts are only needed for live data and trading

## Repository layout

| Path | Purpose |
|---|---|
| `Api/`, `BackgroundServices/` | HTTP contracts and workers (adapters) |
| `Application/`, `Domain/` | Use cases, strategy compiler, catalogs |
| `Services/` | Brokers, data feeds, patterns, backtest, ML, notifications |
| `Data/` | EF Core repositories and migrations |
| `desktop-app/` | Svelte UI (Tauri) |
| `k8s/`, `scripts/` | Kubernetes manifests, deployment scripts |
| `docs/` | Architecture notes, ADRs, release notes |

## Disclaimer

This software can place real orders. Backtest results do not guarantee future performance; use at your own risk.

## License

No license file is present in this repository, so all rights are reserved by the owner by default. Third-party dependencies keep their own licenses.
