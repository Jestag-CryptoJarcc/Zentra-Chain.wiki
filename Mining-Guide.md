# Mining Guide

Zentra is **CPU-mineable** out of the box. Open the **Mining** tab in the wallet, choose how many CPU cores to use, pick a mode, and start. Your hashrate, the network total, your share and blocks found are shown live.

## Choosing cores

The miner uses **one thread per physical core** (no hyperthreading) for clean, efficient hashing. Use the slider to balance speed against keeping your machine responsive.

## Solo vs pool

### Solo mining
Every block you find pays its **full reward directly to your wallet**. Rewards are less frequent but entirely yours — variance is higher.

### Pool mining
All participating miners mine to **one shared pool wallet**. The pool operator distributes the accumulated rewards every payout cycle in proportion to each miner's contributed hashrate, minus a small operator fee. This gives steadier, more predictable earnings.

The whole network shares a single pool: a miner on one machine and a miner on another contribute to the same pot and are both paid from it. You can watch active miners, combined hashrate, pending balance and payouts on the pool page or via the [API](API-Reference).

## Reward maturity

Mining rewards are paid as **coinbase** outputs and need a short maturity period before they can be spent. In the wallet they appear as **Immature** until they mature, then move to **Available**. This is normal and protects against chain reorganisations.

## Command-line mining

You can also mine with a standalone node:

```bash
# mine on devnet
zentrad --network devnet --mine

# low-power keep-alive mining (sips CPU; good for a seed node)
zentrad --network devnet --mine --mine-throttle-ms 20000
```

See also: [Running a Node](Running-a-Node)
