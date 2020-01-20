# Official ODIN Guide to a Headless ODIN Node Galaxy
## Guide written by Pixxl
###### v1.1.2

So you've decided to stake your ODIN on a machine other than your sweet gaming rig, or your grandma's beat up Windows 95? Excellent, well hopefully by the end of this walkthrough you'll have a super sleek Ubuntu Virtual Private Server (*"VPS"*) setup and running [ODIN-Qt](https://github.com/odinblockchain/Odin) headlessly through the `odind` executable.

#### Free Hosting Credits from Digital Ocean!
We are referencing [DigitalOcean] (*"DO"*) throughout this guide. All links to DO are a referral link which will give you $100 of free Credit for your DO account for 60 days. The lowest tier VPS is $5 a month, which has been used to create this guide. Making an account on DO through the referral link here will ultimately give the ODIN project a $25 credit if you end up paying for their service in future.

#### Key Terminology
- **Ø** - A representation of ODIN as a digital currency, 1 Ø = 1 ODIN;
- **VPS** - Virtual Private Server;
- **GUI** - Graphical User Interface;
- **SSH** - Secure SHell;
- **VPS** - Virtual Private Server; A virtual machine running somewhere else remotely;
- **headless** - A non-GUI application;
- **cli** - Command Line Interface;
- **PoS** - Proof of Stake; A blockchain consensus protocol;
- **odind** - The headless ODIN Blockchain wallet;
- **odin-cli** - The way you can talk to the running ODIN Blockchain process;

#### Estimated Time
Approximately 15-30 minutes to complete this process, depending on your typing speed. 

#### Guide Contents
1. SSH Basics
2. VPS Basics
3. Digital Ocean VPS Setup
4. ODIN-Qt Installation
5. Wallet Setup
6. ODIN Address Setup
7. Staking your ODIN
8. Useful odin-cli commands
9. Exporting your address/wallet

## Prerequisites 
1. Familiarity with your computer's Terminal (Mac), Console/PuTTy (Windows), Shell (Linux/Ubuntu).
2. Basic understanding of the command prompt.
3. An Ubuntu machine you can remote-ssh into, like a VPS, see VPS Guide below for details.

### SSH Guide
**If you have an SSH Key generated already, you can skip this section**.

`SSH` provides a secure channel of communication between one computer and another computer. You'll need to generate and have an SSH key on your computer to authenticate yourself when you want to open up communication with your remote server. We will be using [DigitalOcean] throughout this tutorial as a reference. We always end up using the simple SSH Guide provided by Github to generate an SSH Key. Generating an SSH key provides you two files: `id_rsa` and `id_rsa.pub`. The first file is your private key, never share it with anyone you don't know! The second file is your public key. The use of these two files are to securely authenticate yourself on another machine. [View Github SSH Guide](https://help.github.com/articles/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent/)

### VPS Guide
Throughout this guide we will be using [DigitalOcean] as a reference as they provide a very easy to understand interface when it comes to "spinning" up a VPS. Their most basic VPS plan starts at $5 a month which is the min we need currently to run `odind` and begin staking ODN.

## VPS: Digital Ocean Setup
**You can skip this part if you already have a VPS ready to use.**

1. Login to or Sign-up with [DigitalOcean].
2. Add your SSH key to your Account before deploying a VPS.
3. Click on your Account Avatar > **Settings**.
4. Click on **Security** on the left navigation panel.
5. Click on **Add SSH Key**.
6. Copy the contents of `.ssh/id_rsa.pub` or whatever your generated SSH key Public File contains.
7. Paste it into the Modal/window on [DigitalOcean].
8. Provide a name to reference this key.
9. Click **Add SSH Key**.

## VPS: Digital Ocean Droplet Setup
**You can skip this part if you already have a VPS ready to use.**

Once logged in and you have added your SSH key to your [DigitalOcean] account you can create a VPS through their "Droplet" system.

1. Click the green **Create** dropdown menu.
2. Click **Droplets**
3. Make sure **Ubuntu 16.04.3 x64** is selected.
4. Select your Droplet size, the bare minimum is the $5/mo Standard Droplet (_used in this guide_).
5. Select the region you want your VPS to be located.
6. Checkmark the SSH key that matches the label you added.
7. Give it a hostname (_this is not the same as a website url!_)

You will then be redirected to your Droplets Dashboard, you can click on your newly created Droplet and wait for it to finish setting up. Once it is setup, copy the IP Address (ipv4) and move to the next step!

## ODIN-Qt Installation
Once you have setup your VPS and you have the IP address you can use to access it, open up your command prompt interface for your system. In the case of this tutorial, we are using a Mac and will be using iTerm (_similar to Terminal, but for 1337 professionals ;P_). All lines beginning with `#` are code comments and should not be run. Everything else can be copied and pasted to be executed on your VPS.

#### SSH into your VPS
```
# ssh -i PATH_TO_SSH_KEY USER@IP_ADDRESS`
# `-i` Tells your computer to use the SSH Key you specify
# `USER` Is the username you can use to access your VPS
# `IP_ADDRESS` Is the IP address of your VPS
ssh -i ~/.ssh/id_rsa root@123.11.22.123
```

### Building the ODIN Wallet from source
Skip to "Downloading ODIN-Qt" if you prefer to skip building ODIN-Qt from the source (GitHub) repository. Many people prefer to build cryptocurrency wallets from source. While this route can take a little longer, it is definitively viable and you can build the wallet on a cheap VPS. You'll need to follow the steps below to build ODIN-Qt from source.

#### Begin installing dependencies
```
# Update your Ubuntu software package manager
sudo apt-get update

# Install dependencies for building headless odind
sudo apt-get install -f -y build-essential autoconf automake git g++ libtool make unzip wget qt5-default qt5-qmake qtbase5-dev qtbase5-dev-tools libqt5webkit5 libqt5webkit5-dev libqt5qml5 libqt5quickwidgets5 qml-module-qt-labs-settings qtdeclarative5-dev-tools qttools5-dev-tools libboost-all-dev libssl-dev libdb++-dev libdb5.3++-dev libdb5.3-dev libminiupnpc-dev libqrencode-dev libprotobuf-dev pkg-config libevent-dev

# Install Berkley 4.8
sudo add-apt-repository ppa:bitcoin/bitcoin
sudo apt-get update
sudo apt-get install libdb4.8-dev libdb4.8++-dev -y

# Only install the following package IF YOU are using Ubuntu 18.x!
sudo apt-get install libssl1.0-dev -y
```

#### Create a system SWAP file to handle large processing
```
# Setup the system SWAP memory usage to make sure we have enough memory
# to get through odind creation later on.
# More info: https://support.rackspace.com/how-to/create-a-linux-swap-file/
sudo dd if=/dev/zero of=/var/swap.img bs=1024k count=1000
sudo mkswap /var/swap.img
sudo chmod 600 /var/swap.img
sudo swapon /var/swap.img
```

#### Setup the ODIN config directory and config file
```
# Setup ODIN directory and config
# txindex=1/0 is for setting specialized indexing; not normally needed
# rpcuser, rpcpassword, rpcport are OPTIONAL... They are for communicating
# with your ODIN VPS remotely or locally.
mkdir -p ~/.odin && touch $_/odin.conf
config=~/.odin/odin.conf
echo "server=1" >> $config
echo "daemon=1" >> $config
echo "maxconnections=256" >> $config
echo "txindex=0" >> $config
echo "rpcuser=me" >> $config
echo "rpcpassword=123" >> $config
echo "rpcport=22101" >> $config
```

#### Download ODIN-Qt and build `odind`
```
# Download ODIN-Qt Git Repo and go to the downloaded folder/directory
mkdir ~/github
cd ~/github
git clone https://github.com/odinblockchain/Odin.git odin
cd odin

# Setup your build environment
./autogen.sh
./configure

# Build the odind executable file with all processors available
# This will take a *very long time* depending on how many processors
# (CPU cores) you have available...
NPROC=$(nproc)
make -j $NPROC

# Install odind and related binary files to your machine (/usr/local/bin/)
make install

# Alternatively you can create "symlinks" to your local github repo
ln -s ~/github/odin/src/odind /usr/local/bin/odind
ln -s ~/github/odin/src/odin-cli /usr/local/bin/odin-cli
ln -s ~/github/odin/src/odin-tx /usr/local/bin/odin-tx
```

### Downloading ODIN-Qt
If you'd prefer to just download the ODIN-Qt wallet and *not* build from source, you can download the latest stable release of ODIN Blockchain to your VPS and "copy" the special executable files to the appropriate directory. Run the following commands one after another to download, unzip, and copy the files.

```
wget https://github.com/odinblockchain/Odin/releases/download/v1.6.6/odin-1.6.6-x86_64-linux-gnu.tar.gz
tar zxvf odin-1.6.6-x86_64-linux-gnu.tar.gz
cp ./odin-1.6.6/bin/odin* /usr/local/bin/
```

## Post Setup
Hey you've made it this far! If everything was successful you can now run `odind` on your VPS to begin running the ODIN-Qt wallet headlessly! But before you do that, and begin staking there are some commands you should know and run first. Please be aware that it may take some time depending on your connection and how big the blockchain is for you to catch up and download everything.

#### Wallet Setup
After you run `odind` or `odind -daemon` for the first time you **need** to encrypt your wallet for proper wallet/staking setup. The command to encrypt your wallet is `odin-cli encryptwallet somesecurepassword123` where the password can be any mix of letters and numbers. You'll need to remember this when you want to unlock your wallet for staking, sending Ø, or for exporting private keys. After you run that command you are told that the server is stopping, your wallet has been setup properly, and you can continue using `odind`.

**Important:** Please do not use special characters when encrypting your wallet. Some users have reported issues, so to stay on the safe side limit yourself to CamelCase and Numb3rs.

```
user@SERVER:~# odind -daemon
user@SERVER:~# ODIN server starting

user@SERVER:~# odin-cli encryptwallet SECRET_PASSWORD
wallet encrypted; ODIN server stopping, restart to run with encrypted wallet. The keypool has been flushed, you need to make a new backup.
user@SERVER:~# odind -daemon
```

#### First ODIN Address Setup
Now that your `odind` process is running and your wallet is setup you can now generate your first ODIN address!

```
odin-cli getaccountaddress primary
```

This will output a generated ODIN address and assign it to an account ID of `primary`. The account ID is used for some `odin-cli` commands, but otherwise don't worry about it. You can view addresses stored in your wallet with `odin-cli listaddressgroupings` though your generated address may not show up until you've received a transaction.

# We recommend sending a test transaction of a couple Ø to any new wallet to confirm everything is working before you send larger amounts.

#### Staking your Ø
The amount of Ø you have stored in your wallet/address needs to be confirmed **100 times** before that balance can begin contributing to the PoS protocol that ODIN runs on. You may have noticed that after sending Ø to your wallet and unlocking your wallet for staking that `odin-cli getstakingstatus` may show `false` next to the `staking` property:

```
user@vps:~# odin-cli getstakingstatus
{
  "validtime": true,
  "haveconnections": true,
  "walletunlocked": true,
  "mintablecoins": true,
  "enoughcoins": true,
  "mnsync": true,
  "staking status": false
}
```

This means that your ODIN balance has probably not been confirmed enough times yet on the network. To view how many confirmations your incoming transactions are currently at, you can use `odin-cli listunspent` which will display a list of transactions and metadata about each one, including total confirmations.

```
user@vps:~# odin-cli listunspent
...
[
    {
    "txid": "ff43459eb37e61608f81ac10007cffe318f89b4f6ce0c10f0e9cc3b0b31a23cc",
    "vout": 3,
    "address": "ofAb2AdvGKPdDzeqZdncBs7wbjvSZUaNjo",
    "account": "mn07",
    "scriptPubKey": "76a914f494835b5a24ef6b16e8de2c82d9abc7ca6155a188ac",
    "amount": 3.00000000,
    "confirmations": 1568,
    "spendable": true
  }
]
```


## Useful odin-cli commands
Now that you can use `odin-cli` on your VPS there are numerous commands you can send using that executable while your server is running. For a full list, simply enter `odin-cli help` which will output a list of commands available to you. I'll review a couple important ones.

##### Start ODIN-Qt as a Background Process
To start ODIN-Qt in the background, just pass the `-daemon` flag when you run `odind` normally. Also, if you added `daemon=1` to your `odin.conf` file it should start the ODIN Blockchain in the background.

```
odind -daemon
```

##### Unlock your wallet for Staking
To unlock your wallet for staking, you will need to run the proper command and pass the correct information. The command below will unlock my wallet for staking for the next 999,999 seconds.

```
# odin-cli walletpassphrase WALLET_PASSWORD <TIME_SECONDS> <STAKING=true>
odin-cli walletpassphrase mrcoolguyjpeg123 999999 true
```

##### List network information
```
odin-cli getinfo
```

##### List staking information
```
odin-cli getstakingstatus
```


## Exporting your address/wallet
So if there comes a time you'd like to export your address and/or wallet you can do so either through a simple copy of the `wallet.dat` file or by exporting your address and the associated private key. I'll review each method below.

#### Exporting your wallet
To export your wallet locally on your VPS, all you need to do is run the `cp` command to copy your wallet somewhere else, like your VPS user's desktop:
```
sudo cp ~/.odin/wallet.dat ~/wallet.dat
```

Alternatively, you can use a protocol known as `scp` to copy a file from your remote VPS to your local machine.
```
#scp -i PATH_TO_SSH_KEY USER@VPS_IP:PATH_TO_WALLET.DAT LOCAL_MACHINE_PATH
scp -i ~/.ssh/id_rsa root@website.com:/odnuser/.odin/wallet.dat ~/Desktop/backups/wallet.dat
```

#### Exporting your private key
To export your private key you'll first need to know which addresses you have stored in your wallet which can be done by running `odin-cli listaddressgroupings`.

Once you have the address you would like to export the private key for figured out, you'll need to unlock your wallet again. You might have already done so for staking, but unlocking your wallet for exporting a private key and for staking are _two different actions_. As such, you will need to **re-enable staking after you finish exporting your private key!**.

```
# The below command will unlock your wallet for 600 seconds, not for staking!
odin-cli walletpassphrase SUPER_SECRET_PASSPHRASE 600
```

Now that the wallet is unlocked, you can run `odin-cli dumpprivkey <ODN Address>` to export the private key for your chosen public key / ODIN address. Don't forget to unlock your wallet again for **staking** afterwards!

```
odin-cli walletpassphrase SUPER_SECRET_PASSPHRASE 999999 true
```

## Support || Questions || Feedback
Feel free to reach out to the ODIN Team, the ODIN moderators on our Discord or Telegram for help and questions. Additionally, if you have feedback or suggestions on how we can improve this guide, please let us know.

[DigitalOcean]: <https://m.do.co/c/3225c094a079>