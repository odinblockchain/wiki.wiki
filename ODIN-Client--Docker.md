Install [Docker](https://www.docker.com/) and **odind** following the install steps at the [odind-docker](https://github.com/odinblockchain/odind-docker) repo

### Local Wallet Setup (Cold Wallet)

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

(_For example_)
```
# alias your.vps.public.ip:22100 privkey-generated-in-step-2-above transaction-id-in-step6-above 0
mn01 142.93.34.19:22100 5ekM49P26ujZCfPRRYq2uyBWCaRutyp4bhdi1LpWSW3eAprxLMG fdcc165660fe4ea7f56e2320aa28c65b9d51168ce047d41c50df38e74f136088 0
```

### Masternode Wallet (Hot Wallet)
*Note:* After installing ODIN on your Masternode, let it run once to setup the proper directory structure and then stop the ODIN process and continue ahead. Information surrounded by `<` and `>` should be replaced with **your own information**.

1. Edit odin.conf `sudo vi ~/odin-wallet/odin.conf` and enter the following information:
```
rpcuser=<someuser>
rpcpassword=<somepassword>
rpcallowip=127.0.0.1
staking=1
server=1
listen=1
logtimestamps=1
maxconnections=256
externalip=<your_masternode_ip>
masternodeaddr=<your_masternode_ip>
masternode=1
masternodeprivkey=<masternode_private_key>

```

2. Restart your masternode with `docker restart odind-docker`

### Final Steps
Restart your local wallet so the masternode config file is read and accepted. Go to the Masternode page (or Debug Console). If on the Masternode page, click the Masternode you wish to start and click "Start alias". If on the debug console, enter `startmasternode alias false <alias_name>`.

On your Masternode you can confirm it is setup properly by entering:

`docker exec odind-docker odin-cli getmasternodestatus`

### Troubleshooting
Tail debug logs `sudo tail -f ~/odin-wallet/debug.log`

