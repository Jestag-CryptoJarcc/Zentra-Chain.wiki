# How Zentra Works

Zentra is a proof-of-work **BlockDAG** — a generalisation of a blockchain where blocks form a Directed Acyclic Graph instead of a single line.

## Blocks & the DAG

Each block references one or more **parent** blocks. Because miners can produce blocks in parallel, the structure naturally branches. **GhostDAG** consensus then:

1. Selects a **selected parent** chain — the heaviest, best-connected path through the DAG.
2. Colours every other block **blue** (honest, well-connected) or **red** (withheld / poorly connected).
3. Produces a single **deterministic ordering** of all blocks and their transactions that every node agrees on, even when blocks arrive out of order.

This means two miners finding a block at the same time is **normal and safe** — both blocks are kept and merged into the DAG. There are no wasteful orphan races.

## Transactions & the UTXO model

Zentra uses an **unspent-transaction-output (UTXO)** model like Bitcoin. To spend coins you reference earlier outputs as inputs and sign them. A transaction's **fee** is the difference between its inputs and outputs, and the miner claims it in the block's coinbase reward.

## Emission

New ZTR is created only as a block **coinbase** reward:

- Initial reward: **47.56468797 ZTR** per block
- Halves every **525,600 blocks** (~1 year)
- Maximum supply: **50,000,000 ZTR**

Coinbase rewards must **mature** (reach a number of confirmations) before they can be spent.

## Block validation

Every block — whether mined locally or received from a peer — passes a full validation gate before it is accepted:

- **Proof-of-work** meets the required difficulty target
- The **merkle root** matches the transactions
- **No double-spends** — every input exists and is spent at most once
- **Signatures** are valid and **outputs never exceed inputs**
- The **coinbase** never mints more than the block subsidy plus fees
- **Coinbase maturity** is enforced before coins can be spent

Invalid blocks are rejected outright; the chain and UTXO set are only updated atomically when a block fully validates.

## Networking

Nodes connect over a custom peer-to-peer protocol on port 16110. They sync blocks, gossip newly mined blocks for fast propagation, and **exchange peer addresses** so the network self-discovers and meshes. A genesis-hash handshake ensures nodes only sync with peers on the same network.

See also: [Running a Node](Running-a-Node) · [API Reference](API-Reference)
