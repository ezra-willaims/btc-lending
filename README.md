# 📄 Bitcoin-Backed Lending Platform (Clarity Smart Contract)

A decentralized Bitcoin-collateralized lending protocol built on the Stacks blockchain using Clarity smart contracts. This platform enables users to lock BTC as collateral and borrow synthetic assets in a permissionless and transparent manner.

---

## 📌 Table of Contents

- [📄 Bitcoin-Backed Lending Platform (Clarity Smart Contract)](#-bitcoin-backed-lending-platform-clarity-smart-contract)
  - [📌 Table of Contents](#-table-of-contents)
  - [🧭 System Overview](#-system-overview)
  - [🏛 Contract Architecture](#-contract-architecture)
    - [🔧 Initialization](#-initialization)
    - [💰 Lending Logic](#-lending-logic)
    - [🛡 Governance \& Oracles](#-governance--oracles)
  - [📦 Key Features](#-key-features)
  - [📊 Data Structures](#-data-structures)
    - [📁 Global Variables](#-global-variables)
    - [🗺 Maps](#-maps)
  - [🔍 Function Reference](#-function-reference)
    - [🔓 Public Functions](#-public-functions)
    - [📖 Read-Only Functions](#-read-only-functions)
  - [⚠️ Error Codes](#️-error-codes)
  - [🔐 Governance \& Controls](#-governance--controls)
  - [🧪 Testing and Deployment](#-testing-and-deployment)
  - [🔐 Security Considerations](#-security-considerations)
  - [✅ Status](#-status)
  - [📄 License](#-license)

---

## 🧭 System Overview

This smart contract implements a **Bitcoin-backed lending system**, allowing users to:

- Deposit BTC as collateral (represented by synthetic or wrapped BTC tokens).
- Request loans if sufficiently collateralized.
- Repay loans along with accrued interest.
- Undergo liquidation if collateral falls below the threshold.
- Update system parameters (admin only).

The system relies on a price feed for BTC and maintains safe lending ratios through enforced collateralization and liquidation logic.

---

## 🏛 Contract Architecture

The architecture consists of:

### 🔧 Initialization

- The platform must be initialized once by the contract owner using `initialize-platform`.

### 💰 Lending Logic

- **Collateral Deposit**: Simulated through `deposit-collateral`.
- **Loan Issuance**: Loan is created with `request-loan` based on the current BTC price and collateral.
- **Interest Calculation**: Interest accrues over block time, calculated during repayment.
- **Loan Repayment**: Paid in full using `repay-loan`, which unlocks the collateral.
- **Liquidation**: If collateral ratio falls below threshold, the loan can be liquidated via `check-liquidation`.

### 🛡 Governance & Oracles

- Admin functions allow updating:

  - Collateral ratio
  - Liquidation threshold
  - Price feed for assets

---

## 📦 Key Features

- ✅ **Collateralization Enforcement** — Minimum ratio (e.g., 150%) is enforced before loan issuance.
- 🔒 **Loan State Management** — Loans can be active, repaid, or liquidated.
- 📉 **Liquidation Trigger** — Automated check via `check-liquidation` to protect protocol solvency.
- 🧮 **On-Chain Interest Calculation** — Dynamic interest based on block height.
- 📊 **Platform Statistics** — Transparent view into system metrics.
- 🔐 **Owner-Only Governance Controls** — Ensures secure parameter management.
- ⚖️ **Error Codes for Robustness** — Strong validation and error handling.

---

## 📊 Data Structures

### 📁 Global Variables

| Variable                   | Description                                    |
| -------------------------- | ---------------------------------------------- |
| `platform-initialized`     | Bool flag to enable/disable core functionality |
| `minimum-collateral-ratio` | Minimum % (e.g., 150%) to approve loan         |
| `liquidation-threshold`    | % at which liquidation is triggered            |
| `platform-fee-rate`        | Flat platform fee (currently unused in logic)  |
| `total-btc-locked`         | Tracks total BTC collateral in platform        |
| `total-loans-issued`       | Increments to assign unique loan IDs           |

---

### 🗺 Maps

| Map                 | Purpose                                                           |
| ------------------- | ----------------------------------------------------------------- |
| `loans`             | Stores per-loan data (borrower, amount, collateral, status, etc.) |
| `user-loans`        | Tracks loan IDs per borrower                                      |
| `collateral-prices` | Stores price per asset ("BTC")                                    |

---

## 🔍 Function Reference

### 🔓 Public Functions

| Function                       | Description                                    |
| ------------------------------ | ---------------------------------------------- |
| `initialize-platform`          | One-time setup by the contract owner           |
| `deposit-collateral`           | Add BTC to platform (simulated)                |
| `request-loan`                 | Request a loan by locking BTC collateral       |
| `repay-loan`                   | Repay an active loan and release collateral    |
| `update-collateral-ratio`      | Governance: update collateralization threshold |
| `update-liquidation-threshold` | Governance: update liquidation threshold       |
| `update-price-feed`            | Governance: set asset price (e.g., BTC)        |

### 📖 Read-Only Functions

| Function             | Description                            |
| -------------------- | -------------------------------------- |
| `get-loan-details`   | Get full metadata of a loan by ID      |
| `get-user-loans`     | List of active loan IDs for a user     |
| `get-platform-stats` | Aggregated metrics of protocol         |
| `get-valid-assets`   | Lists supported collateral asset types |

---

## ⚠️ Error Codes

| Code   | Description             |
| ------ | ----------------------- |
| `u100` | Not authorized          |
| `u101` | Insufficient collateral |
| `u102` | Below minimum threshold |
| `u103` | Invalid amount          |
| `u104` | Already initialized     |
| `u105` | Not initialized         |
| `u106` | Invalid liquidation     |
| `u107` | Loan not found          |
| `u108` | Loan not active         |
| `u109` | Invalid loan ID         |
| `u110` | Invalid price           |
| `u111` | Invalid asset           |

---

## 🔐 Governance & Controls

Only the `CONTRACT-OWNER` (set at deployment) may call:

- `initialize-platform`
- `update-collateral-ratio`
- `update-liquidation-threshold`
- `update-price-feed`

All governance parameters are validated to ensure they remain within safe operational limits (e.g., minimum collateral ratio must be ≥ 110%).

---

## 🧪 Testing and Deployment

This contract should be tested using:

- **Clarinet** (Stacks development framework)
- **Mocking Price Feeds** for `"BTC"` via `update-price-feed`
- Test scenarios for:

  - Sufficient vs. insufficient collateral
  - Accurate interest accrual across blocks
  - Edge cases in liquidation threshold
  - Loan repayment and state transitions

---

## 🔐 Security Considerations

- **Price Oracle Trust**: Ensure `update-price-feed` is restricted to a trusted oracle or admin-controlled automation.
- **Loan Abuse Prevention**: Collateral ratio logic must be tested under extreme market conditions.
- **Front-Running Risk**: Minimal due to deterministic execution, but caution in production.
- **Storage Limits**: `user-loans` list capped at 10 loans per user.

---

## ✅ Status

🟢 **Ready for internal testing**

> Note: Collateral token integration (e.g., xBTC) and real BTC locking is expected to be handled via external contracts or SIP-010 compliant wrappers.

---

## 📄 License

MIT License — Free to use and modify under open-source license terms.
