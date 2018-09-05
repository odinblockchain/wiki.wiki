## Blockchain Technical Details

| Spec                    | Details                |
| ----------------------- | ---------------------- |
| Trading Symbol          | ODIN                   |
| Initial Supply          | xx,xxx,xxx             |
| Current Supply          | xx,xxx,xxx             |
| Circulating Supply      | xx,xxx,xxx             |
| Block Reward            | xx                     |
| Min Tx Fee              | xx.xx                  |
| Algorithm               | NIST5                  |
| PoW Difficulty Algorithm| Dark Gravity Wave v3.0 |
| PoS Difficulty Algorithm| Blackcoin PoS v3.0     |
| Consensus Model         | PoS (after block 7500) |
| Staking Return          | XX%                    |
| Block Time              | 90 Seconds             |
| Confirmation            | 6 Blocks (~9 Minutes)  |
| Block Size              | 1 MB                   |
| PubKey Addr             | 75                     |
| Script Addr             | 125                    |
| RPC Port                | 52541                  |
| P2P Port                | 52543                  |
| Protocol Support        | IPV4, IPV6, TOR        |

#### Blackcoin Proof of Stake (*"PoSv3"*) v3.0
PoSv3 was developed by Pavel Vasin and implemented in the Blackcoin project. It is an updated version of the original "PoSv1" developed and implemented by Peercoin, and improves upon PoSv2. PoSv3 prevents what is referred to as a "short-range" attack where it was possible to iteratively mine an alternative blockchain by iterating through previous block times.

##### Resources:
[Blackcoin Project](https://blackcoin.org/)

[Blackcoin PoS v3.0 Whitepaper](https://bravenewcoin.com/assets/Whitepapers/Blackcoin-POS-3.pdf)

#### Dark Gravity Wave (*"DGW"*) v3.0
DGW is an open source mining difficulty re-adjustment algorithm developed by Evan Duffield (creator of X11/Darkcoin/Dash) and is known to provide a non-linear adjustment in a faster method. This algorithm was only utilized on ODIN Blockchain during the PoW Pre-mine prior to the Ragnarök Release.

##### Resources:
[Dash Project](https://www.dash.org/)
[DGW Source](https://gist.github.com/GeertJohan/b28da8105babf0553f21)

