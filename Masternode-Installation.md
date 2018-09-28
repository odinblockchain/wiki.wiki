## Installation

### Qt GUI Wallet
1. #### [› From ODIN Releases Page](/odinblockchain/odin/releases/)

### Headless (non-GUI)
There are 3 ways to install `odind`:

1. #### [› From pre-compiled binaries](/odinblockchain/wiki/wiki/odin-client--binaries)
2. #### [› Compiling from source](/odinblockchain/wiki/wiki/Install-an-Odin-Masternode-from-source)
3. #### [› Using docker](/odinblockchain/wiki/wiki/odin-client--docker) 

## Configuration
After installation regardless of platform perform the following steps:

### Local Wallet Setup (Cold Wallet)
*Note:* All generated details about your new masternode setup should be stored on a notepad or somewhere safe and accessible to you for proper setup.

1. Open debug console (*Tools -> Debug console*)
2. Generate a new private key for your masternode:
  - `masternode genkey`
3. Generate a local address for your masternode:
  - `getaccountaddress mn01`
4. Send a transaction with **exactly 25,000** ODIN to the address generated
5. Wait a few minutes for this transaction to be accepted on the blockchain
6. Find the Masternode transaction and transaction number in your debug console:
  - `masternode outputs`
7. Open your local masternode config file (*Tools -> Masternode Config File*)
8. Add your masternode information into a new line:

```
# Format:
# alias IP:port masternodeprivkey collateral_output_txid collateral_output_index
mn01 127.0.0.1:22100 5xxx... 2xxx... 0
```

### Masternode Wallet (Hot Wallet)
*Note:* After installing ODIN on your Masternode, let it run once to setup the proper directory structure and then stop the ODIN process and continue ahead. Information surrounded by `<` and `>` should be replaced with **your own information**.

1. Edit the `odin.conf` file and enter the following information:
```
rpcuser=<someuser>
rpcpassword=<somepassword>
rpcallowip=127.0.0.1
staking=1
server=1
listen=1
daemon=1
logtimestamps=1
maxconnections=256
externalip=<your_masternode_ip>
bind=<your_masternode_ip>
masternodeaddr=<your_masternode_ip>
masternode=1
masternodeprivkey=<masternode_private_key>

```

2. Start your Masternode wallet again

### Final Steps
Restart your local wallet so the masternode config file is read and accepted. Go to the Masternode page (or Debug Console). If on the Masternode page, click the Masternode you wish to start and click "Start alias". If on the debug console, enter `startmasternode alias false <alias_name>`.

On your Masternode you can confirm it is setup properly by entering `odin-cli startmasternode local false`.

