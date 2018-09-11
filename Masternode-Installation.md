## Installation
There are 3 ways to install odind:

1. #### [› From pre-compiled binaries](/odinblockchain/wiki/wiki/mn-binaries)
2. #### [› Compiling from source](/odinblockchain/wiki/wiki/Install-an-Odin-Masternode-from-source)
3. #### [› Using docker](/odinblockchain/wiki/wiki/mn-docker) 

## Configuration
After installation regardless of platform perform the following steps

1. Open your local wallet, Tools -> Debug console
2. Enter the command ```masternode keygen``` and note the key
3. Generate a new address and give it a label masternode1
4. Send **exactly 25,000** ODIN to this address
5. Tools -> Debug console and enter the command ```masternode outputs``` and note this key
6. sudo vi ~/.odin/odin.conf and paste the following, where ```masternodeprivkey``` is the key from step 2. above
```
rpcuser=anyuser
rpcpassword=anypassword
rpcallowip=127.0.0.1
staking=1
server=1
listen=1
daemon=1
logtimestamps=1
maxconnections=256
masternode=1
masternodeprivkey=xxxxxxxxxxxx
```
