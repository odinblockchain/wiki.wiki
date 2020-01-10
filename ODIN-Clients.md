# ODIN Blockchain Interfaces

## ODIN-QT Wallet
You can find the latest ODIN-QT wallets here
[GitHub Release - v1.6.6](https://github.com/odinblockchain/Odin/releases/tag/v1.6.6). These are the graphical user interfaces (GUI) that allow you to interact with the ODIN Blockchain. Please find your OS in the chart below and download the respective file name from the linked release page. Direct downloads are not available on this page to ensure you download a safe version of the wallet.

| Operating System | GitHub Download Link |
| ---------------- | -------------------- |
| Linux | [odin-1.6.6-x86_64-linux-gnu.tar.gz](https://github.com/odinblockchain/Odin/releases/download/v1.6.6/odin-1.6.6-x86_64-linux-gnu.tar.gz) |
| Mac (OSX) | [odin-1.6.6-osx.dmg](https://github.com/odinblockchain/Odin/releases/download/v1.6.6/odin-1.6.6-osx.dmg) |
| Mac (High Sierra+) | [odin-1.6.6-osx-high-sierra.dmg](https://github.com/odinblockchain/Odin/releases/download/v1.6.6/odin-1.6.6-osx-high-sierra.dmg) |
| Windows 32 | [odin-1.6.6-win32.zip](https://github.com/odinblockchain/Odin/releases/download/v1.6.6/odin-1.6.6-win32.zip) |
| Windows 64 | [odin-1.6.6-win64.zip](https://github.com/odinblockchain/Odin/releases/download/v1.6.6/odin-1.6.6-win64.zip) |


## ODIN Wallet Binary

You can find the latest ODIN-QT binaries here
[GitHub Release](https://github.com/odinblockchain/Odin/releases/tag/v1.4.2). These are the direct binary files/executables that provide no GUI and require you to interact via the Command Line / Shell. This is also known as a "Headless" version. Direct downloads are not available on this page to ensure you download a safe version of the wallet.

#### Explanation of files

##### `odind`
This is the primary ODIN executable. This file will run the ODIN Blockchain and allow you to interface with it via the `odin-cli` executable. To run this in the background pass the `-daemon` flag when using — `./odind -daemon`

##### `odin-cli`
This is the Command Line Interface (CLI) for the ODIN Blockchain. If you have the blockchain running locally, you pass commands to this executable which will interface with ODIN — `./odin-cli help`

| Operating System | GitHub Download Link |
| ---------------- | -------------------- |
| Linux | [odin-1.6.6-x86_64-linux-gnu.tar.gz](https://github.com/odinblockchain/Odin/releases/download/v1.6.6/odin-1.6.6-x86_64-linux-gnu.tar.gz) |