# HoodBet subgraph — Goldsky

PoolTogether V5 subgraph for HoodPot on **Robinhood Chain** (`robinhood-mainnet`).

## Setup

```bash
yarn install
cp .env.example .env   # add GOLDSKY_API_KEY from app.goldsky.com
```

## Build

```bash
yarn all-robinhood
```

## Deploy

```bash
goldsky subgraph deploy hoodbet/1.0.0 --path . --token "$GOLDSKY_API_KEY"
```

Public endpoint (after deploy):

```
https://api.goldsky.com/api/public/project_<id>/subgraphs/hoodbet/1.0.0/gn
```

## Contracts indexed

| Contract | Address |
|----------|---------|
| TwabController | `0x534eb000af980efe5dc8f7b1b579c3c4baf87942` |
| PrizePool | `0x14e5004a757a85439fc379c8acd5b3b3cdf47344` |
| PrizeVaultFactory | `0xa81b8281586115a228763a584734325beb71e5c2` |
| TpdaLiquidationPairFactory | `0x00049fce2de06310805693b00b63755ca6b22fe7` |
| TpdaLiquidationRouter | `0xed291bd7ab47d82361f0cbdacbbae0347c530184` |

Start block: `8664950`

## HoodPoints extension

See `schema-hood.graphql` for future `$HOOD` tier entities (merge after token launch).
