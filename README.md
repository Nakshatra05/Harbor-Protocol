# ⚓ Harbor Protocol

**Protected Liquidity for Volatile Markets**

Harbor Protocol is a decentralized liquidity infrastructure that allows liquidity providers to earn AMM fees **without taking directional market risk**.

Instead of exposing LPs to impermanent loss, Harbor actively neutralizes price exposure using on-chain hooks and a decentralized verification network. Liquidity stays productive. Risk stays contained.

---

## 🌊 Why Harbor

Liquidity providers are structurally exposed to volatility. When prices move, LP positions bleed value.
Harbor is designed to change that.

By continuously offsetting AMM exposure with external positions, Harbor transforms LPs from *short-volatility* participants into **risk-managed fee earners**.

No manual rebalancing. No trusted keepers. No opaque black boxes.

---

## 🧩 Core Design

Harbor is built as a modular system with clear separation of concerns:

* **AMM Layer** – Liquidity is deployed directly into Uniswap V4 pools
* **Exposure Tracking** – Real-time aggregate position monitoring via hooks
* **Verification Layer** – Decentralized operators validate hedge intent
* **Execution Layer** – External venues are used to offset exposure
* **Vault Layer** – Collateral, margin, and risk are managed in one place

Each layer can evolve independently without breaking the system.

---

## ⚙️ How It Works

1. Users deposit assets into the **Harbor Vault**
2. The vault supplies liquidity to a Uniswap V4 pool
3. Price movement changes the pool’s exposure
4. Harbor detects the imbalance and generates an offset request
5. Decentralized operators verify market conditions
6. A hedge is executed to bring exposure back toward neutral

The goal is simple: **fees in, volatility out**.

---

## 🛠 Architecture Overview

* **Uniswap V4 Hooks**
  Track pool state and exposure at execution time

* **EigenLayer AVS**
  Decentralized operators validate price data and hedge signals

* **Execution Adapter**
  Places offsetting positions on external venues (currently Lighter V2)

* **Oracle Layer**
  Independent price verification using Pyth Network

* **Vault System**
  Handles deposits, withdrawals, margin, and emergency controls

---

## 🔐 Risk Controls

Harbor is designed with conservative defaults:

* Rebalances only trigger past defined exposure thresholds
* Minimum hedge sizes prevent unnecessary execution
* Oracle validation is required before any external action
* Emergency pause allows halting rebalances during abnormal conditions
* Capital recall mechanism protects collateral during extreme volatility

---

## 🚀 Current Deployment

* Network: **Arbitrum Sepolia**
* Core contracts: **Deployed and verified**
* Frontend dashboard: **Live**
* Test coverage: **100% passing**
* Hedging venue: **Lighter V2**
* Oracle provider: **Pyth Network**
* Operator network: **EigenLayer AVS active**

Cross-chain deposits via LI.FI are integrated and pending full testnet availability.

---

## 🧪 Developer Quickstart

```bash
# Install dependencies
npm install

# Build contracts
forge build

# Run test suite
forge test

# Start operator node
cd operator
npm run start
```

---

## 📦 Contract Layout

* `HarborHook.sol` – Uniswap V4 hook logic
* `HarborVault.sol` – Asset and margin management
* `PositionTracker.sol` – Aggregate exposure calculation
* `ExecutionAdapter.sol` – External venue integration
* `AVSServiceManager.sol` – Operator coordination

---

## 🔭 Roadmap

* Mainnet deployment on Arbitrum
* Support for additional hedging venues
* Advanced exposure strategies (beyond delta)
* Real-time performance analytics
* Permissionless operator onboarding

---

## 📄 Documentation

Detailed system design, mathematical foundations, and security assumptions are available in the Harbor whitepaper.

---

## 🤝 Contributing

Harbor is under active development.
Contributions, reviews, and ideas are welcome.

---

## 📬 Contact

Twitter: @Naksh005
Email: nakshatragoel05@gmail.com

---

**Harbor Protocol**
*Liquidity should weather the storm.*


