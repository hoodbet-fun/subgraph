# HoodBet subgraph — Goldsky

Fork [GenerationSoftware/pt-v5-subgraph](https://github.com/GenerationSoftware/pt-v5-subgraph) into this directory.

## Deploy (free tier)

```bash
npm install -g @goldskycom/cli
goldsky login
goldsky subgraph deploy hoodbet/1.0.0 --path .
```

Free limits: 3 subgraphs, 2250 worker-hours/mo, 100k entities ([Goldsky pricing](https://goldsky.com/pricing)).

## Robinhood network

Add to `networks.json`:

```json
{
  "robinhood": {
    "chainId": 4663,
    "address": "0x14e5004a757a85439fc379c8acd5b3b3cdf47344",
    "startBlock": 8664950
  }
}
```

## HoodPoints extension

See `schema-hood.graphql` for `$HOOD` balance + tier entities.

## Env for apps

```env
VITE_SUBGRAPH_URL=https://api.goldsky.com/api/public/project_<id>/subgraphs/hoodbet/1.0.0/gn
```
