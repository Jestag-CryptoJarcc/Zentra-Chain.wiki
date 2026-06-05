# Installation

## Download

Get the latest build for your platform from the [**Releases page**](https://github.com/Jestag-CryptoJarcc/Zentra-Chain/releases/latest). Every bundle contains the **Core Wallet** (`zentra-qt`) and the **node daemon** (`zentrad`) it runs in the background.

| Platform | File | Run |
|---|---|---|
| Windows | `zentra-windows-x64.zip` | unzip, run `zentra-qt.exe` |
| Linux | `zentra-linux-x64.tar.gz` | extract, run `./bin/zentra-qt` |
| macOS | `zentra-macos.tar.gz` | extract, run the wallet |

The wallet automatically starts its own node, connects to the network's seed nodes, and syncs the chain. There is nothing to configure to get started.

## Updating

The wallet checks for new releases on startup. When one is available, a banner appears with **Update & Restart** — it downloads the latest release and swaps the binaries for you. You can also re-download from the Releases page at any time.

## Build from source

Requires a recent [Rust](https://rustup.rs) toolchain.

```bash
git clone https://github.com/Jestag-CryptoJarcc/Zentra-Chain.git
cd Zentra-Chain
cargo build --release

./target/release/zentra-qt                                   # wallet
./target/release/zentrad --network devnet --data-dir ./data  # node
```

## Where data is stored

The wallet and node keep their data in a `zentra-data` folder next to the executable: the chain database, your wallet seed, and settings. Back up your recovery phrase separately — see the [Wallet Guide](Wallet-Guide).
