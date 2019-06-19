
> ## UPDATE:  Please use this more simple setup guide while we update this main wiki.
> [mrblister's Master Node setup guide](https://github.com/odinblister/odin/blob/master/mn_guide.pdf)
> (This PDF guide is the fastest way to get a master node up and running!)


***

### Contents

* [Introduction](https://github.com/odinblockchain/wiki/wiki/_new#introduction)
* [Configuration of your Control Wallet](https://github.com/odinblockchain/wiki/wiki/_new#configuration)
   * [VPS Remote Wallet Install](https://github.com/odinblockchain/wiki/wiki/_new#vps-remote-wallet-install)
* [Configuration of your Masternode](https://github.com/odinblockchain/wiki/wiki/_new#configuration-cont)
* [Start your Masternode](https://github.com/odinblockchain/wiki/wiki/_new#start-your-masternode)
* [FAQ](https://github.com/odinblockchain/wiki/wiki/ODIN-Masternode-Setup-Guide/_edit#faq)

### Introduction
This guide is for a single masternode, on a Ubuntu 16.04 64bit server (VPS) running headless and will be controlled from the wallet on your local computer (Control wallet). The wallet on the VPS will be referred to as the Remote wallet. You will need your server details for progressing through this guide.

***

First the basic requirements:

1. 25,000 ODIN; The collateral
2. A primary computer; This will run the control wallet with your 25,000 Ø
3. A Virtual Private Server *("VPS")*; This machine must be on 24/7

The basic reasoning for these requirements is that you are allowed to keep your ODIN safely in your own, local wallet, while your Masternode is hosted remotely in a secure fashion.


### Configuration
Note: The auto zODIN minter should be disabled during this setup to prevent auto-minting of your Masternode collateral. BEFORE unlocking your wallet, you can disable auto-minting in the control wallet option menu.

1) Using the control wallet, enter the debug console (Tools > Debug console) and type the following command:

`masternode genkey (This will be the Masternode’s privkey. We will use this later.)`

2) Using the control wallet still, enter the following command:

`getaccountaddress chooseAnyNameForYourMasternode`

3) While still in the control wallet, send 25,000 ODIN to the address you generated in step 2 (Be 100% sure that you entered the address correctly. You can verify this when you paste the address into the "Pay To:" field; The label will auto-populate with the name you chose. Also, make sure this is exactly 25,000 ODIN; No less, no more.)
– **Be absolutely 100% sure that this is copied correctly. Then check it again. We cannot help you if you send 25,000 ODIN to an incorrect address.**

4) After a few minutes, enter the following command into the console from your control wallet:

`masternode outputs`
 (This gets the proof of transaction of sending 25,000)

5) Still on the main computer, go into the ODIN data directory, by default in Windows it’ll be

`%Appdata%/ODIN`

or Linux

`~/.odin`

Find masternode.conf and add the following line to it:

` <Name of Masternode(Use the name you entered earlier for simplicity)> <Unique IP address>:22100 <The result of Step 1> <Result of Step 4> <The number after the long line in Step 4>`

`Example: MN1 31.14.135.27:22100 o92WPpkqbr7sr6Si4fdsfssjjapuFzAXwETCrpPJubnrmU6aKzh o8f4965ea57a68d0e6dd384324dfd28cfbe0c801015b973e7331db8ce018716999 1`

Substitute it with your own values and without the “<>”s


### VPS Remote wallet install
7) Install the latest version of the ODIN wallet onto your Masternode. The latest version can be found here: 
https://github.com/odinblockchain/Odin/releases

1. Go to your home directory:

`cd ~`

2. From your home directory, download the latest version from the official ODIN GitHub repository:

`wget https://github.com/odinblockchain/Odin/releases/download/v1.4.2/odin-1.4.2-x86_64-linux-gnu.tar.gz`

* The link above is for Ubuntu (or similar), make sure you choose the correct version of the core wallet if you are not using Ubuntu from: 

`https://github.com/odinblockchain/Odin/releases`

3. Unzip and extract:

`tar -zxvf odin-1.4.2-x86_64-linux-gnu.tar.gz`

4. Go to your ODIN 1.4.2 bin directory:

`cd ~/odin-1.4.2/bin`

5. Note: If this is the first time running the wallet in the VPS, you’ll need to attempt to start the wallet

`./odind -daemon`

 this will place the config files in your ~/.odin data directory
* press 
`CTRL+C`
 to exit / stop the wallet then continue to step 8


### Configuration Cont.
8) Now on the masternodes, find the ODIN data directory here.(Linux: ~/.odin)

`cd ~/.odin`

9) Open the ODIN.conf by typing
`vi ODIN.conf`
 then press `i` to go into insert mode and make the config look like this:

> `rpcuser=long random username`
> `rpcpassword=longer random password`
> `rpcallowip=127.0.0.1`
> `server=1`
> `daemon=1`
> `logtimestamps=1`
> `maxconnections=256`
> `masternode=1`
> `externalip=your unique public ip address`
> `masternodeprivkey=Result of Step 1`

Make sure to replace rpcuser and rpcpassword with your own.

10) to exit the editor press 
`esc`
then 
`:wq!`
then press enter


### Start your Masternode
11. Finally, you need to start the following in this order:
– Start the daemon client in the VPS. First go back to your installed wallet directory, 

`cd ~/odin-1.4.2/bin`

and then start the wallet using 

`./odind -daemon`

– From the Control wallet debug console

`startmasternode alias false <mymnalias>`

where <mymnalias> is the name of your Masternode alias (without brackets)

The following should appear:
> “overall” : “Successfully started 1 Masternodes, failed to start 0, total 1”,
> “detail” : [
> {
> “alias” : “<mymnalias>”,
> “result” : “successful”,
> “error” : “”
> }

– Back in the VPS (remote wallet), start the Masternode

`./odin-cli startmasternode local false`

– The following message should appear:
> "masternode successfully started"

12. Use the following command to check status:

`./ODIN-cli masternode status`

You should see something like:

> {
> “txhash” : “334545645643534534324238908f36ff4456454dfffff51311”,
> “outputidx” : 0,
> “netaddr” : “45.11.111.111:51472”,
> “addr” : “o6fujc45645645445645R7TiCwexx1LA1”,
> “status” : 4,
> “message” : “Masternode successfully started”
> }

Congratulations! You have successfully created your Masternode!

Now the Masternode setup is complete, you are safe to remove “enablezeromint=0” from the ODIN.conf file of the control wallet.

***

### FAQ

Tearing down a Masternode
> 1) How do I stop running MN1 on my VPS host and delete MN1 from my ‘ODIN Core – Wallet’?

a) ./odin-cli stop from the Masternode to stop the wallet.
b) Then from your controller wallet PC, edit your masternode.conf, delete the MN1 Masternode line entry.
c) Now restart the controller wallet.
d) your 25,000 Ø will now be unlocked.

> 2) How do I get the 25,000 Ø that I’ve sent back to my MN1 address at the beginning of the MN1 setup?

You don’t need to “get that back” as it is already in your wallet.
Being in a different address is not an issue as that is also your address.

> 3) Can I use this 25k Ø normally on my wallet then again, and sell it or stake it normally like before?
Yes