## Blockchain Technical Details

| Spec                    | Details                |
| ----------------------- | ---------------------- |
| Trading Symbol          | ODIN                   |
| Currency Symbol         | Ø                      |
| Initial Supply          | 99,000,000             |
| Current Supply          | 99,000,000             |
| Circulating Supply      | 99,000,000             |
| Block Reward            | 355*                   |
| Min Tx Fee              | 0.0001                 |
| Algorithm               | NIST5                  |
| PoW Difficulty Algorithm| Dark Gravity Wave v3.0 |
| PoS Difficulty Algorithm| Blackcoin PoS v3.0     |
| Consensus Model         | PoS (after block 3600) |
| Masternode Staking      | 60%                    |
| Regular Wallet Staking  | 40%                    |
| Target Block Time       | 120 Seconds            |
| Confirmation            | 5 Blocks (~10 Minutes) |
| Minimum Staking Age     | 720 Blocks (~24 Hours) |
| Max Block Size          | 2 MB                   |
| PubKey Addr             | 115                    |
| Script Addr             | 57                     |
| P2P Port                | 22100                  |
| RPC Port                | 22101                  |
| Testnet P2P Port        | 12100                  |
| Testnet RPC Port        | 12101                  |
| Protocol Support        | IPV4, IPV6, TOR        |

#### *ODIN Block Reward
The Block Reward scheme for the ODIN Blockchain decreases overtime after reaching certain pre-determined milestones. These milestones are estimated time periods and correlate to what the current block height is for ODIN. Additionally, the rewards are divided up between Masternode Staking, Wallet Staking, and Community Budgets.

#### [› Learn more about rewards](/odinblockchain/wiki/wiki/Blockchain-Consensus#block-rewards)

#### Blackcoin Proof of Stake (*"PoSv3"*) v3.0
PoSv3 was developed by Pavel Vasin and implemented in the Blackcoin project. It is an updated version of the original "PoSv1" developed and implemented by Peercoin, and improves upon PoSv2. PoSv3 prevents what is referred to as a "short-range" attack where it was possible to iteratively mine an alternative blockchain by iterating through previous block times.

#### [› Learn more about the Blackcoin Project](https://blackcoin.org/)
#### [› Learn more about Blackcoin PoS v3.0](https://bravenewcoin.com/assets/Whitepapers/Blackcoin-POS-3.pdf)


#### Dark Gravity Wave (*"DGW"*) v3.0
DGW is an open source mining difficulty re-adjustment algorithm developed by Evan Duffield (creator of X11/Darkcoin/Dash) and is known to provide a non-linear adjustment in a faster method. This algorithm was only utilized on ODIN Blockchain during the PoW Pre-mine prior to the Ragnarök Release.

#### [› Learn more about the Dash Project](https://www.dash.org/)
#### [› Learn more about DarkGravityWave](https://gist.github.com/GeertJohan/b28da8105babf0553f21)

