# YOLO SigmaChain

YOLO SigmaChain is a planned proof-of-work blockchain forked from the Ergo node at v6.0.8. It uses Autolykos v2, the same proof-of-work as Ergo. Contracts are written in ErgoScript, with Sigma 6.0 active from the first block.

**Status: a public testnet has been running since 2 December 2026. There is no mainnet.** Testnet coins have no value, the testnet may be reset, and there is nothing to buy. No node or wallet build for the testnet has been published, and the public node source cannot follow it yet, so you cannot run your own node on it. You can look at the chain in the explorer, and make a limited set of queries and submit transactions through the node API below.

## The public testnet

| | |
|---|---|
| Explorer | <https://testnet-explorer.yolochain.org> |
| Node API, a limited set of routes | <https://testnet-node.yolochain.org/info> |
| Seed node | `testnet-seed.yolochain.org:9120` |

## At a glance

| | |
|---|---|
| Block time | 30 seconds |
| Block reward | 37.5 YOLO for the first year, 18.75 for the second, 9.375 for the third, then 4.6875 YOLO per block for about 22 more years |
| Total supply | 177,291,451 YOLO |
| Reward split | 93% miner, 4% treasury, 3% liquidity fund, enforced by the emission contract |
| Premine | None. No founders allocation |
| Treasury and liquidity fund | 2-of-3 multisig contracts with a 72 hour wait on chain |

The full parameter table is in the [yolo-contracts README](https://github.com/YOLO-Sigmachain/yolo-contracts#parameters).

## Repositories

Seven of the nine repositories below are forks. They are published as forks so that every change from the original project can be seen in GitHub's compare view. Each fork's README starts with what it changes and which upstream commit it starts from.

| Repository | What it is | Fork of |
|---|---|---|
| [yolo-contracts](https://github.com/YOLO-Sigmachain/yolo-contracts) | The five contracts that exist from the first block, their tests, the fund signing tool, and the guides | Not a fork |
| [yolo-peg](https://github.com/YOLO-Sigmachain/yolo-peg) | Draft contracts, version 0, for a peg between YOLO and Ergo. Not in service | Not a fork |
| [yolo-node](https://github.com/YOLO-Sigmachain/yolo-node) | The node. The source on `main` cannot follow the public testnet yet: it has an older mining rule | [ergoplatform/ergo](https://github.com/ergoplatform/ergo) |
| [yolo-explorer](https://github.com/YOLO-Sigmachain/yolo-explorer) | Block explorer: indexer, API and web frontend | [arkadianet/kadia-explorer](https://github.com/arkadianet/kadia-explorer) |
| [yolo-wallet-web](https://github.com/YOLO-Sigmachain/yolo-wallet-web) | Browser extension wallet | [nautls/nautilus-wallet](https://github.com/nautls/nautilus-wallet) |
| [yolo-graphql](https://github.com/YOLO-Sigmachain/yolo-graphql) | The GraphQL server the web wallet calls | [nautls/ergo-graphql](https://github.com/nautls/ergo-graphql) |
| [yolo-explorer-backend](https://github.com/YOLO-Sigmachain/yolo-explorer-backend) | The chain indexer and database behind the GraphQL server | [ergoplatform/explorer-backend](https://github.com/ergoplatform/explorer-backend) |
| [yolo-wallet-mobile](https://github.com/YOLO-Sigmachain/yolo-wallet-mobile) | Mobile and desktop wallet | [minotaur-ergo/minotaur-wallet](https://github.com/minotaur-ergo/minotaur-wallet) |
| [yolo-sigma-rust](https://github.com/YOLO-Sigmachain/yolo-sigma-rust) | The signing library the mobile wallet bundles, with the YOLO address prefix added | [ergoplatform/sigma-rust](https://github.com/ergoplatform/sigma-rust) |

No wallet build and no node build for the public testnet has been released. The one release of yolo-node is a test build for a private devnet on your own machine. The wallets are not in any app store or extension store.

## Where to start

| If you want to | Read |
|---|---|
| See what differs from Ergo when building on YOLO | [Developer guide](https://github.com/YOLO-Sigmachain/yolo-contracts/blob/main/docs/developer-guide.md) |
| Understand the launch contracts, one transaction at a time | [Launch contracts](https://github.com/YOLO-Sigmachain/yolo-contracts/blob/main/docs/launch-contracts.md) |
| See what the node changes from Ergo | [Node changes](https://github.com/YOLO-Sigmachain/yolo-contracts/blob/main/docs/node-changes.md) |
| Mine on a test chain with a GPU | [Solo mining guide](https://github.com/YOLO-Sigmachain/yolo-contracts/blob/main/docs/solo-mining-guide.md) |

## What has been tested, and what does not exist yet

Both lists are kept in the [yolo-contracts README](https://github.com/YOLO-Sigmachain/yolo-contracts#what-has-been-tested). In short: each contract has its own test suite, and a GPU mines the public testnet. Node and wallet builds for the testnet, node source that can follow it, a faucet, a mainnet and the final signer keys for the two funds do not exist yet.

## Licences

Licences differ by repository. Each README states the licence that applies and where it comes from.
