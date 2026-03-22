# stellar-soroban-ui-kit

> A modular, accessible, and production-ready React UI component library for
> building dApps on the Stellar / Soroban ecosystem.

[![npm version](https://img.shields.io/npm/v/stellar-soroban-ui-kit.svg)](https://www.npmjs.com/package/stellar-soroban-ui-kit)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Storybook](https://img.shields.io/badge/Storybook-FF4785?logo=storybook&logoColor=white)](https://stellar-soroban-ui-kit.vercel.app)
[![Drips Wave](https://img.shields.io/badge/Drips-Wave%20Program-blue)](https://drips.network)

---

## Overview

Building on Stellar Soroban today means reinventing the same UI wheels:
wallet connection flows, transaction confirmation dialogs, asset pickers,
and network status indicators. `stellar-soroban-ui-kit` solves this by
providing a **composable, themeable, and fully typed** component library
that plugs directly into any React or Next.js project targeting Stellar.

Every component ships with:
- ♿ **ARIA-compliant accessibility** out of the box
- 🎨 **Full Tailwind theming** via CSS variables
- 🧪 **Unit + integration tests** using Vitest and Testing Library
- 📖 **Storybook stories** for live documentation

---

## Technical Architecture

### Stack

| Layer | Technology |
|---|---|
| Framework | React 18 + TypeScript |
| Styling | Tailwind CSS + CVA (class-variance-authority) |
| Stellar SDK | `@stellar/stellar-sdk`, `@stellar/freighter-api` |
| Storybook | v7 (component docs & playground) |
| Testing | Vitest + @testing-library/react |
| Bundler | Vite (library mode) |
| Publishing | Changesets + npm |

### Core Components

- **`<WalletConnect />`** — Detects and connects Freighter, xBull, and Albedo
  wallets; exposes `onConnect`, `onDisconnect` callback props.
- **`<TransactionModal />`** — Pre-built modal for signing & broadcasting
  Soroban transactions; shows fee, sequence number, and simulated result.
- **`<AssetSelector />`** — Searchable dropdown for Stellar assets with
  on-chain lookup via Horizon API.
- **`<NetworkBadge />`** — Displays current network (Mainnet / Testnet /
  Futurenet) with color coding.
- **`<TxStatusToast />`** — Real-time toast notifications for transaction
  lifecycle (pending → success → failed).

### Custom Hooks
```ts
// Connect and sign with any Stellar wallet
const { wallet, connect, disconnect } = useWallet();

// Invoke a Soroban contract function
const { invoke, result, isLoading } = useSorobanContract(contractId);

// Subscribe to transaction status
const { status, txHash } = useTxStatus(txHash);
```

---

## 🌊 Drips Wave Program

This repository is an **active participant in the
[Drips Wave Program](https://drips.network)** — a funding initiative that
compensates open-source contributors for solving scoped GitHub issues.

### How to Participate

1. **Browse Open Issues**
   Go to the [Issues tab](../../issues) and filter by the label that matches
   your skill level:
   - 🟢 `drips:trivial` — Docs, typo fixes, adding Storybook stories (~1–2 hrs)
   - 🟡 `drips:medium` — New component, hook, or test suite (~4–8 hrs)
   - 🔴 `drips:high` — Core architecture, new wallet adapter, full component
     with tests + story (~1–3 days)

2. **Register on Drips**
   - Visit [drips.network](https://drips.network)
   - Connect your Ethereum-compatible wallet (used for reward payouts)
   - Navigate to the **"Explore"** tab and search for this repository

3. **Claim Your Issue**
   - Comment on the GitHub issue: `"I'd like to work on this — claiming via
     Drips Wave"`
   - The maintainer will assign you and register the bounty on Drips

4. **Submit Your Work**
   - Fork the repo, create a branch: `git checkout -b feat/your-feature`
   - Open a Pull Request referencing the issue number
   - After merge, the Drips reward is released to your wallet automatically

5. **Earn Rewards**
   Rewards are paid in **USDC or DAI** based on issue complexity. Amounts are
   posted on each issue thread before you claim.

> 💡 First-time contributors: check out our
> [CONTRIBUTING.md](./CONTRIBUTING.md) for setup instructions.

---

## Project Structure
```
stellar-soroban-ui-kit/
├── src/
│   ├── components/
│   │   ├── WalletConnect/        # Multi-wallet connection component
│   │   ├── TransactionModal/     # Tx signing & broadcast modal
│   │   ├── AssetSelector/        # On-chain Stellar asset picker
│   │   ├── NetworkBadge/         # Mainnet / Testnet indicator
│   │   └── TxStatusToast/        # Real-time tx lifecycle toasts
│   ├── hooks/                    # useSorobanContract, useWallet, useTxStatus
│   ├── utils/                    # Horizon helpers, XDR formatters
│   └── types/                    # Shared TypeScript interfaces
├── stories/                      # Storybook stories per component
├── tests/
│   ├── unit/                     # Vitest unit tests
│   └── integration/              # Multi-component interaction tests
├── docs/                         # Additional documentation
├── scripts/                      # Build & publish automation
├── tailwind.config.ts
├── tsconfig.json
└── package.json
```

---

## Getting Started
```bash
# Install
npm install stellar-soroban-ui-kit

# Run Storybook locally
npm run storybook

# Run tests
npm run test
```

---

## License

MIT ©  waveforge-labs contributors
