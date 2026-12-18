# yn-token-dashboard

A small Next.js dApp that reads an ynETH liquid restaking token on the Holesky testnet, shows the connected wallet's balance, and lets the wallet deposit ETH into the token contract.

Live: https://yn-token-dashbaord.vercel.app (the deployment keeps the repository's former, misspelled name)

## What it does

- Connects a wallet through Web3Modal.
- Reads the token's symbol, name, decimals and total supply, and the connected account's token balance.
- Provides a Deposit ETH form that calls `depositETH` on the contract, waits for the receipt and refreshes the balance.

The token address (`0xE328...bB7`) is in `blockchain/contracts/index.ts`. The ABI is `blockchain/contracts/ynETH/abi.json`. The only chain configured is Holesky.

## How it works

- `hooks/useTokenData.ts` batches the four token reads with wagmi `useReadContracts` and the user balance with `useReadContract`. Both are TanStack Query queries, and the balance query is `enabled` only once an account is connected. After a deposit, the balance query is invalidated so it refetches.
- `hooks/useETHBalance.ts` reads the native balance used to check the deposit amount.
- `providers/Web3Provider.tsx` exposes the account, chain id and connection state through context.
- `blockchain/configs/wagmi.ts` builds the wagmi config with Web3Modal, cookie storage and SSR enabled.

## Stack

Next.js 14 (App Router), React 18, TypeScript, wagmi 2, viem 2, TanStack Query 5, Web3Modal 4, Tailwind CSS.

## Setup

Requires Node.js 18.17 or newer and Yarn, and a WalletConnect project ID.

```
yarn install
echo "NEXT_PUBLIC_PROJECT_ID=<your WalletConnect project id>" > .env.local
yarn dev
```

The app runs at http://localhost:3000. The config throws at startup if `NEXT_PUBLIC_PROJECT_ID` is not set. To deposit, use a wallet on Holesky with test ETH.

## Scripts

| Script | What it does |
| --- | --- |
| `yarn dev` | Start the development server |
| `yarn build` / `yarn start` | Production build and server |
| `yarn lint` | Run `next lint` |

## Status and limitations

This is a small assignment-style demo from 2024. There are no automated tests.

- Holesky is a testnet, and the contract address is fixed in source.
- Deposit validation is minimal: an invalid or too-large amount sets an error message but the transaction is still submitted.
- Deposit results are reported with browser alerts.
- Token data is fetched once per mount with default query settings; there is no polling.
