# FAQ

### Is Zentra live on mainnet?
Not yet. Zentra is on **Devnet** while the network, tooling and security are hardened. Mainnet follows after a series of upgrades.

### My newly mined balance shows as "Immature" — is that normal?
Yes. Coinbase rewards need a short maturity period before they can be spent. The amount moves from **Immature** to **Available** automatically after enough confirmations.

### Do I need to open any ports to use the wallet?
No. The wallet dials out to the network and works behind a router or firewall. You only need to open ports if you want to run a public seed node (16110) or host a website/explorer (16112).

### What happens if two miners find a block at the same time?
Both blocks are kept and merged into the DAG. GhostDAG orders them deterministically, and any conflicting transactions are resolved by that canonical order — nothing is lost to an orphan race.

### Can someone forge blocks or mint extra coins?
No. Every block passes a full validation gate (proof-of-work, signatures, no double-spends, capped coinbase, coinbase maturity) before it is accepted, whether it is mined locally or received from a peer. Invalid blocks are rejected outright.

### Solo or pool — which should I choose?
**Solo** pays the full reward of any block you find directly to you, with higher variance. **Pool** gives steadier earnings by splitting all pool miners' rewards by hashrate. See the [Mining Guide](Mining-Guide).

### How do I back up my wallet?
Write down your **24-word recovery phrase** and store it offline. It is the only way to restore your funds. Never share it with anyone. You can also enable an on-disk password under Settings.

### Where can I see the chain / my transactions?
Through a block explorer that reads a node's [public API](API-Reference), or directly in the wallet's Transactions tab.

### How do I update the wallet?
The wallet notifies you when a new release is available and can update itself. You can also re-download from the [Releases page](https://github.com/Jestag-CryptoJarcc/Zentra-Chain/releases/latest).

### Lost your question here?
Open an issue on [GitHub](https://github.com/Jestag-CryptoJarcc/Zentra-Chain/issues).
