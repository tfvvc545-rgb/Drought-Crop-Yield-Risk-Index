# Drought Crop Yield Risk Index

This project implements a parametric insurance index for staple crop yield loss driven by drought-related agroclimatic stresses. It is built with [Clarinet](https://docs.hiro.so/clarinet) and Clarity smart contracts.

## Concept Overview

The **Drought-Crop-Yield-Risk-Index** provides a rules-based structure to estimate yield risk from three key climate drivers:

- **Soil moisture deficits** – persistent periods where soil moisture is below normal
- **Heat stress days** – days with maximum temperature above a user-defined threshold (e.g. 35°C)
- **Evapotranspiration anomalies** – deviations of reference ET0 from its historical climatology

These physical indicators are transformed into an index that proxies seasonal yield loss. Payouts are triggered automatically when the index drops below predefined thresholds.

> Note: This repository is a technical prototype. It does **not** include any price feed, legal, or regulatory components required for live insurance products.

## Contract Architecture

The system is implemented with two Clarity contracts (no trait or cross-contract calls):

1. **`agroclimate-oracle`**  
   Stores transparent, on-chain time series of agroclimatic indicators and computes a simple drought stress index for a given season.

2. **`yield-payouts`**  
   Manages index-based protection positions for farmers or pools. It records policy-like positions, their coverage parameters, and tracks when they have been settled.

Each contract is self-contained and does not depend on the other at runtime, which keeps the design simple and easier to audit.

## Data & Index Logic (Conceptual)

The oracle contract is designed around the following concepts:

- **Regions & seasons** – identified by arbitrary `uint` identifiers supplied by the data publisher.
- **Indicators per season**
  - Cumulative soil moisture deficit score
  - Count of heat stress days (Tmax > 35°C or any configured threshold)
  - Cumulative evapotranspiration anomaly score
- **Normalized index** – a composite score derived from the three indicators using simple linear weights and clipping to a 0–100 range.

The payout contract uses this index conceptually (without cross-contract calls) and allows storage of an **index value at policy creation time** so that payouts can be simulated deterministically in tests.

## Workflows

### 1. Data Publisher Workflow

1. **Register a publisher** (optional, depending on the chosen access model).
2. **Submit seasonal indicators** for a `(region-id, season-id)` pair.
3. **Update indicators** if more accurate data becomes available before a cutoff time.
4. **Lock a season** to prevent further edits once the index is considered final.

### 2. Protection Buyer Workflow

1. A farmer (or pool) is represented by a principal address.
2. A position is opened in `yield-payouts` with:
   - A reference `(region-id, season-id)`
   - The stored drought index value
   - Payout thresholds and notional amount
3. After the season ends, anyone can call a settlement function that:
   - Compares the stored index to the chosen trigger and exit levels
   - Computes a linear payout percentage between these levels
   - Marks the position as settled and records the payout amount

> Implementation note: to keep the contracts self-contained and avoid cross-contract calls, the actual index number is stored directly in `yield-payouts` when a position is created.

## Design Goals

- **Simplicity first** – focus on representable, deterministic logic over full real-world complexity.
- **Transparency** – all parameters and state transitions are on-chain and queryable.
- **No traits or cross-contract calls** – all logic remains local to each contract.

## Project Layout

Key files and directories:

- `Clarinet.toml` – Clarinet project configuration
- `package.json` – NPM configuration and Clarinet tooling scripts
- `contracts/` – Clarity smart contracts (added on the development branch)
- `tests/` – JavaScript/TypeScript tests for contracts
- `settings/` – Network and deployment configuration

## Development

### Requirements

- Node.js and npm
- Clarinet CLI
- Git and GitHub CLI (for repository and PR management)

### Common Commands

From the project root:

- `clarinet check` – Type check and analyze all contracts
- `clarinet console` – Open a local console for contract interaction
- `npm test` – Run the Vitest test suite (when tests are added)

## Branching Strategy

- **`main`** – Contains the Clarinet project initialization files and project documentation (including this README).
- **`development`** – Contains active smart contract code and related changes. Contracts are created and iterated on here before being merged into `main` via pull requests.

## Disclaimer

This project is provided for educational and prototyping purposes only. It is **not** production-ready and should not be used to secure real funds without a thorough audit, validation of the underlying datasets, and appropriate regulatory and risk management review.