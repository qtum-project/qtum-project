![Qtum Wallet guide hub](assets/qtum-wallet-core-staking-swap-download-profile-banner.png)

# Qtum Wallet

The official Qtum Core Wallet account: a desktop wallet and full node for the Qtum network, with guides for every task.

<p align="center"><a href="https://github.com/qtum-project/qtum-wallet/blob/HEAD/LICENSE"><img src="assets/badge-license.svg" alt="License"></a> <a href="https://github.com/qtum-project/qtum-wallet/releases/latest"><img src="assets/badge-release.svg" alt="Release"></a></p>

## Downloads - v30.4

<p align="center"><a href="https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-win-setup.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`Qtum-core-wallet-v30.4-win-setup.exe`](https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-win-setup.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`Qtum-core-wallet-v30.4-macos.dmg`](https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`Qtum-core-wallet-v30.4-linux.zip`](https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-linux.zip) |


> One download, three guide hubs and a full node in your own hands.

## What Qtum Wallet does

Qtum Wallet is the desktop wallet and full node for the Qtum proof-of-stake network. It keeps your keys on your own computer, downloads and checks the Qtum blockchain, and shows balances from the chain rather than from a company server. Holders send and receive QTUM and QRC20 tokens, stake QTUM from their own machine, swap between QTUM, BTC and USDT on three USDT networks, and test smart contracts in regtest and testnet modes. The wallet is protected by a recovery phrase, a backup file and an optional passphrase, and SegWit addresses are available in p2sh-segwit and bech32 formats.

## Guides by need

| Need | Repository | Start with |
| --- | --- | --- |
| Get, verify and install the wallet | [qtum-wallet](https://github.com/qtum-project/qtum-wallet) | [Qtum Wallet download guide](https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-wallet-download.md) |
| Fix wallet errors and manage tokens | [qtum-wallet-guide](https://github.com/qtum-project/qtum-wallet-guide) | [What Qtum Wallet is and what it does](https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-wallet-what-is.md) |
| Stake QTUM and follow rewards | [qtum-staking-guide](https://github.com/qtum-project/qtum-staking-guide) | [How to stake QTUM in Qtum Wallet](https://github.com/qtum-project/qtum-staking-guide/blob/HEAD/qtum-wallet-staking.md) |
| Swap QTUM, BTC and USDT | [qtum-swap-guide](https://github.com/qtum-project/qtum-swap-guide) | [How Qtum Wallet swaps work](https://github.com/qtum-project/qtum-swap-guide/blob/HEAD/qtum-wallet-swap.md) |
| Build with contracts on the Qtum EVM | [qtum-evmone](https://github.com/qtum-project/qtum-evmone) | [Smart contracts in Qtum Wallet](https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-wallet-smart-contracts.md) |
| Run Qtum services in containers | [qtum-docker](https://github.com/qtum-project/qtum-docker) | [Full node setup and disk planning](https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-wallet-full-node-setup.md) |

## How to start with Qtum Wallet

1. Download the installer for your platform from the release page and compare its SHA-256 value with the published one.
2. Install Qtum Wallet and open it. The node starts syncing with the Qtum network.
3. Create a new wallet, write the recovery phrase on paper and save a wallet backup file.
4. Add a passphrase so the wallet file is encrypted.
5. Wait for the sync to finish, then send, receive, stake or swap.

The wallet works on Windows, macOS and Linux. A first sync downloads the chain and can take a while; the full node guide covers the disk space to set aside. For help with any step, open the repository for that need in the table above. Each guide answers one task and links to the next. The current build is Qtum Core Wallet v30.4, and the release page lists the files for all three platforms.

## Popular questions

### Is Qtum Wallet open source?

Yes. The project is released under the MIT license, and the LICENSE file sits in the main repository.

### Can I stake QTUM from the wallet?

Yes. The wallet stakes from your own computer once the node is synced and the wallet is unlocked for staking. The <a href="https://github.com/qtum-project/qtum-staking-guide/blob/HEAD/qtum-wallet-staking.md">staking guide</a> gives the four steps.

### Which USDT networks does the swap support?

The built-in swap supports USDT on Ethereum (ERC-20), TRON (TRC-20) and Qtum (QRC-20). The <a href="https://github.com/qtum-project/qtum-swap-guide/blob/HEAD/qtum-wallet-swap-networks.md">USDT networks guide</a> lists the networks that are not supported.

### How do I check the download before I install?

Compare the SHA-256 value of the file with the value on the release page. The <a href="https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-wallet-verify-download.md">verification guide</a> shows the command for each platform.

### Do I need an account to use Qtum Wallet?

No. The wallet creates no online account and asks for no personal details. Your keys, your recovery phrase and your funds stay on your own computer.

### Which coins can I swap?

The built-in swap supports QTUM, BTC and USDT, with USDT on Ethereum (ERC-20), TRON (TRC-20) or Qtum (QRC-20). The coins guide lists every supported pair.

### Can I restore my wallet on a new computer?

Yes. Install the current release and restore from your recovery phrase or your wallet backup file. The <a href="https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-wallet-restore-seed-phrase.md">restore guide</a> covers both paths.

## How the repositories fit together

Each repository has one job. qtum-wallet holds the application, the release files and the checksums, and it is the only place the download buttons point to. The three guide hubs hold the articles: qtum-wallet-guide for the wallet itself, qtum-staking-guide for rewards and delegation, and qtum-swap-guide for the built-in swap. qtum-evmone holds the EVM implementation that runs contracts on the Qtum network, and qtum-docker holds the container images for running Qtum services. Every guide links to the release page for the current files and to other guides for the next step, so a reader can move from a first download to staking or swapping without leaving the account.

## Repositories

- [qtum-wallet](https://github.com/qtum-project/qtum-wallet) is the main repository: the Qtum Core Wallet for Windows, macOS and Linux with the release files, install commands and SHA-256 checksums.
- [qtum-project](https://github.com/qtum-project/qtum-project) is this profile repository: the starting page for the guides and the download buttons.
- [qtum-wallet-guide](https://github.com/qtum-project/qtum-wallet-guide) holds 24 guides that cover download, install, verification, backups, restores, sync, tokens, node setup and development modes.
- [qtum-staking-guide](https://github.com/qtum-project/qtum-staking-guide) holds 9 guides on staking QTUM, reward timing, delegation, hardware wallets, unlocking and staking risk.
- [qtum-swap-guide](https://github.com/qtum-project/qtum-swap-guide) holds 10 guides on the built-in swap, its fees, coins, networks, failures, refunds and availability.
- [qtum-evmone](https://github.com/qtum-project/qtum-evmone) is the EVM implementation used with the Qtum network for smart contract execution.
- [qtum-docker](https://github.com/qtum-project/qtum-docker) provides Docker images for running Qtum services in containers.
