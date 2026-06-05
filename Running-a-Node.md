# Running a Node

Anyone can run a full node to strengthen the network and have a trusted view of the chain. The wallet already runs one for you, but you can also run the daemon standalone on a server.

## Basic node

```bash
zentrad --network devnet --data-dir ./zentra-data
```

## Useful flags

| Flag | Purpose |
|---|---|
| `--network devnet` | Which network to join |
| `--data-dir <path>` | Where to store the chain & wallet data |
| `--mine` | Mine on this node |
| `--mine-throttle-ms <n>` | Sleep `n` ms after each block (low-power keep-alive) |
| `--pool` | Run as a mining-pool operator |
| `--connect <host:port>` | Manually connect to a peer |

## Ports

| Port | Purpose | Expose? |
|---|---|---|
| **16110** | Peer-to-peer | **Yes** — so other nodes/wallets can connect |
| **16111** | JSON-RPC (full, admin) | **No** — keep private/localhost only |
| **16112** | Read-only `/rpc` API | Optional — for explorers/sites |

## Peer discovery

Nodes ship with built-in seed peers and **exchange peer addresses** with each other, so a new node automatically discovers and connects to the rest of the network — no manual peer list required. You can still add a peer by hand with `--connect` or from the wallet's Network tab.

## Running as a pool operator

A pool operator collects all pool miners' rewards in a shared wallet and pays them out by hashrate.

```bash
zentrad --network devnet --pool
```

The operator node must hold the pool wallet seed (in `pool_wallet.txt` in its data dir) so it can sign payout transactions. Only the node whose seed matches the shared pool address can pay out; everyone else simply mines into it.

## Production deployment (systemd)

For a hardened, always-on seed node, run `zentrad` under systemd with a dynamic user and resource limits. A full example unit is in [`deploy/SEED-NODE.md`](https://github.com/Jestag-CryptoJarcc/Zentra-Chain/blob/main/deploy/SEED-NODE.md).

## Hosting a website/explorer

The node exposes a **read-only** `/rpc` API on port 16112. A website or block explorer is hosted **separately** (e.g. nginx serving static files and proxying `/rpc` to a node). The node itself does not serve a website. See the [API Reference](API-Reference).
