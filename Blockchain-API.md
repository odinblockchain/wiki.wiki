# ODIN Blockchain API
ODIN Blockchain uses the Inspect API which provides direct access to information about our chain. This API is currently made free and available to the public to use. While the API is still under development for public release, you can find a list of available endpoints below which can all be accessed in your browser or through a simple `GET` request.

All responses are formatted as `JSON` and include a `status` property which should always return `ok` unless an error occurred. The only responses that do not return as `JSON` are endpoints under the `RAW` category. These responses are sent back as raw text.

For any endpoint that has a piece of the URI that starts with a colon (`:any`) replace it with a value that should be used.

## Official Mainnet API URL
> https://inspect.odinblockchain.org

### General Endpoints

| Endpoint Name | Endpoint URI | Example Link |
| ------------- | ------------ | ------------ |
| `api/` | Version of API | [Open](https://inspect.odinblockchain.org/api/) |
| `api/stats` | Version, blockchain stats (blockheight, total supply, circulating supply, connections, last price, ticker/coin) | [Open](https://inspect.odinblockchain.org/api/stats) |
| `api/supply` | Total supply | [Open](https://inspect.odinblockchain.org/api/supply) |
| `api/richlist` | total supply, circulating supply, richlist weight (percent, total sum), richlist distribution (top 25%, top 50%, top 100%, remainder), richlist (array of top 100 addresses with a balance, received, sent) | [Open](https://inspect.odinblockchain.org/api/richlist) |
| `api/connections` | Array of any peers that have ever been seen by this node | [Open](https://inspect.odinblockchain.org/api/connections) |
| `api/search/:any` | Determines if the given parameter `any` is a `transaction`, `block`, or `address` | [Open](https://inspect.odinblockchain.org/api/search/1000) |

### RAW Endpoints

| Endpoint Name | Endpoint URI | Example Link |
| ------------- | ------------ | ------------ |
| `api/raw/total_masternodes` | Masternode count | [Open](https://inspect.odinblockchain.org/api/raw/total_masternodes) |
| `api/raw/total_supply` | Total supply of blockchain | [Open](https://inspect.odinblockchain.org/api/raw/total_supply) |
| `api/raw/circuluating_supply` | Total circulating supply | [Open](https://inspect.odinblockchain.org/api/raw/circulating_supply) |

### Metric Endpoints

| Endpoint Name | Endpoint URI | Example Link |
| ------------- | ------------ | ------------ |
| `api/metrics/balancesGT/:amount` | Query to count number of addresses with balances exceeding an given amount | [Open](https://inspect.odinblockchain.org/api/metrics/balancesGT/1000) |

### Address Endpoints

| Endpoint Name | Endpoint URI | Example Link |
| ------------- | ------------ | ------------ |
| `api/address/:address` | Details of a given address (received sum, send sum, minted sum, balance, last activity, first activity) | [Open](https://inspect.odinblockchain.org/api/address/op_return) |
| `api/address/:address/balance` | Balance of a given address | [Open](https://inspect.odinblockchain.org/api/address/op_return/balance) |
| `api/address/:address/transactions` | Returns an array of transactions, paginated. | [Open](https://inspect.odinblockchain.org/api/address/op_return/transactions) |

### Block Endpoints

| Endpoint Name | Endpoint URI | Example Link |
| ------------- | ------------ | ------------ |
| `api/block/:blockHeight` | Information about a given block height | [Open](https://inspect.odinblockchain.org/api/block/1000) |
| `api/block/:blockHash` | Information about a given block hash | [Open](https://inspect.odinblockchain.org/api/block/a039641b0d00eb71b3ff0ac7c9cfe4b782908bddaf7e16e10b24760263185fbc) |

### Transaction Endpoints

| Endpoint Name | Endpoint URI | Example Link |
| ------------- | ------------ | ------------ |
| `api/tx/:txid` | Information about a given transaction ID/hash | [Open](https://inspect.odinblockchain.org/api/tx/df275d713fcf5e78e7e8369d640201d46736c0d2255e31ce45bd5aa0206f861f) |