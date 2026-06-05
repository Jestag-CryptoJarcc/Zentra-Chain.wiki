# API Reference

A Zentra node exposes a **read-only** JSON-RPC API at `/rpc` on its web port (16112). It is safe to expose publicly — account-changing and admin methods are **never** available through it. Websites and explorers use this endpoint to read live chain data.

## Calling the API

Send an HTTP `POST` with a JSON-RPC body:

```bash
curl -s http://YOUR_NODE:16112/rpc \
  -H 'content-type: application/json' \
  -d '{"jsonrpc":"2.0","method":"getDagInfo","params":[],"id":1}'
```

CORS is enabled, so browser-based front-ends can call it directly.

## Read-only methods

### Chain, blocks & transactions
| Method | Params | Returns |
|---|---|---|
| `getDagInfo` | — | height, selected tip, tips, network |
| `getRecentBlocks` | — | recent blocks with transactions |
| `getBlockByHash` | `[hash]` | a block by its hash |
| `getBlockDetail` | `[id]` | detailed block view |
| `getTransaction` | `[txid]` | a transaction |
| `getTransactionDetail` | `[txid]` | detailed transaction view |
| `getAddressDetail` | `[address]` | address summary |
| `getBalance` | `[address]` | balance in zents (1 ZTR = 100,000,000 zents) |
| `getMempool` | — | pending transactions |

### Network & mining
| Method | Returns |
|---|---|
| `getNetworkInfo` | peers, combined network hashrate, mempool |
| `getMiningStatus` | difficulty, network hashrate, emission |
| `getMiningInfo` | mining details |

### Pool & AMM
| Method | Returns |
|---|---|
| `poolGetInfo` | pool address, active miners, pending, paid, payout timer |
| `poolGetMiners` | per-miner hashrate and share |
| `poolGetPayouts` | payout history |
| `poolJoin` / `poolHeartbeat` | register a miner / report hashrate |
| `getPoolState` | AMM liquidity pool state |

### Faucet
| Method | Returns |
|---|---|
| `faucetInfo` | faucet address, balance, claim amount |
| `faucetClaim` | request a faucet payout (rate-limited) |

## Blocked methods

Anything that changes state — `sendTransfer`, `startMining`, `stopMining`, `stopNode`, `addPeer`, `poolSetMode`, key/seed operations, etc. — is **rejected** with `method not allowed via public API`. Those remain available only on the node's private RPC (port 16111, localhost).

## Units

Balances and amounts are in **zents**: `1 ZTR = 100,000,000 zents`.
