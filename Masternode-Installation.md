There are 3 ways to install odind:

1. #### [› From pre-compiled binaries](/odinblockchain/wiki/wiki/mn-binaries)
2. #### [› Compiling from source](/odinblockchain/wiki/wiki/Install-an-Odin-Masternode-from-source)
3. #### [› Using docker](/odinblockchain/wiki/wiki/mn-docker) 

After installation regardless of platform perform the following steps

1. Open your local wallet, Tools -> Debug console
2. Enter the command ```masternode keygen``` and note the key
3. Generate a new address and give it a label masternode1
4. Send **exactly 25,000** ODIN to this address
5. Tools -> Debug console and enter the command ```masternode outputs``` and note this key
6. 6sudo nano ~/.phore/phore.conf
