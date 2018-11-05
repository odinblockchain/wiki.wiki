### ODIN
* **Ø**: The currency symbol used for ODIN; equals `1.0` ODIN.

* **ø**: The currency symbol used for fractions of ODIN; equals `0.00000001` ODIN.

* **OE**: ODIN Ecosystem.

* **ODP**: ODIN Decentralised Platform.

* **ODA**: ODIN Decentralised Application.

* **ODE**: ODIN Decentralised Extension.

* **OM**: ODIN Messenger.


### Cryptography

See also: http://en.wikipedia.org/wiki/Public-key_cryptography

* **Computational infeasibility**: a process is computationally infeasible if it would take an impracticably long time (eg. billions of years) to do it for anyone who might conceivably have an interest in carrying it out. Generally, 2<sup>80</sup> computational steps is considered the lower bound for computational infeasibility.

* **Hash**: a hash function (or hash algorithm) is a process by which a piece of data of arbitrary size (could be anything; a piece of text, a picture, or even a list of other hashes) is processed into a small piece of data (usually 32 bytes) which looks completely random, and from which no meaningful data can be recovered about the document, but which has the important property that the result of hashing one particular document is always the same. Additionally, it is crucially important that it is computationally infeasible to find two documents that have the same hash. Generally, changing even one letter in a document will completely randomize the hash; for example, the SHA3 hash of "Saturday" is `c38bbc8e93c09f6ed3fe39b5135da91ad1a99d397ef16948606cdcbd14929f9d`, whereas the SHA3 hash of Caturday is `b4013c0eed56d5a0b448b02ec1d10dd18c1b3832068fbbdc65b98fa9b14b6dbf`. Hashes are usually used as a way of creating a globally agreed-upon identifier for a particular document that cannot be forged.

* **Encryption**: encryption is a process by which a document (**plaintext**) is combined with a shorter string of data, called a **key** (eg. `c85ef7d79691fe79573b1a7064c19c1a9819ebdbd1faaab1a8ec92344438aaf4`), to produce an output (**ciphertext**) which can be "decrypted" back into the original plaintext by someone else who has the key, but which is incomprehensible and computationally infeasible to decrypt for anyone who does not have the key.

* **Public key encryption**: a special kind of encryption where there is a process for generating two keys at the same time (typically called a **private key** and a **public key**), such that documents encrypted using one key can be decrypted with the other. Generally, as suggested by the name, individuals publish their public keys and keep their private keys to themselves.

* **Digital signature**: a digital signing algorithm is a process by which a user can produce a short string of data called a "signature" of a document using a private key such that anyone with the corresponding public key, the signature, and the document can verify that (1) the document was "signed" by the owner of that particular private key, and (2) the document was not changed after it was signed. Note that this differs from traditional signatures where you can scribble extra text onto a document after you sign it and there's no way to tell the difference; in a digital signature any change to the document will render the signature invalid.


### Blockchains

See also: https://bitcoin.org/en/vocabulary

* **Address**: an address is essentially a unique identifier representing a public key belonging to a particular user. This is similar to a physical address or an email.

* **Transaction**: a transaction is a digitally signed message authorizing some particular action associated with the blockchain. In a currency, the dominant transaction type is sending currency units or tokens to someone else; in other systems actions like registering domain names, making and fulfilling trade offers and entering into contracts are also valid transaction types.

* **Block**: a block is a package of data that contains zero or more transactions, the hash of the previous block ("parent"), and optionally other data. Because each block (except for the initial "genesis block") points to the previous block, the data structure that they form is called a "blockchain".

* **State**: the set of data that a blockchain network strictly needs to keep track of, and that represents data currently relevant to applications on the chain. In a currency, this is simply balances; in more complex applications this could refer to other data structures that the application in question needs to keep track of (eg. who has what domain name, what is the status of a given contract, etc). The **post-state** of a block is the state after executing all transactions in the ancestors of the block starting from the genesis going up to and including the transactions in that block itself.

* **History**: the past transactions and blocks. Note that the state is a deterministic function of the history.

* **Account**: an account is an object in the state; in a currency system, this is a record of how much money some particular user has; in more complex systems accounts can have different functions.

* **Mining**: mining is the process of repeatedly aggregating transactions, constructing a block and trying different nonces until a nonce is found that satisfies the **Proof-of-Work** condition. If a miner gets lucky and produces a valid block, they are granted a certain number of coins as a reward as well as all of the transaction fees in the block, and all miners start trying to create a new block containing the hash of the newly generated block as their parent.

* **Forging**: similar to mining, forging refers to the work done by **validators** in a **Proof-of-Stake** blockchain consensus model. Forgers process and forge a newly generated block onto the blockchain.

* **Stale**: a stale is a block that is created when there is already another block with the same parent out there; stales typically get discarded and are wasted effort.

* **Fork**: a situation where two blocks are generated pointing to the same block as their parent, and some portion of miners see one block first and some see the other. This may lead to two blockchains growing at the same time. Generally, it is mathematically near-certain that a fork will resolve itself within four blocks as miners on one chain will eventually get lucky and that chain will grow longer and all miners switch to it; however, forks may last longer if miners disagree on whether or not a particular block is valid.

* **Double spend**: a deliberate fork, where a user with a large amount of mining power sends a transaction to purchase some product, then after receiving the product creates another transaction sending the same coins to themselves. The attacker then creates a block, at the same level as the block containing the original transaction but containing the second transaction instead, and starts mining on the fork. If the attacker has more than 50% of all mining power, the double spend is guaranteed to succeed eventually at any block depth. Below 50%, there is some probability of success, but it is usually only substantial at a depth up to about 2-5; for this reason, most cryptocurrency exchanges, gambling sites and financial services wait until six blocks have been produced ("six confirmations") before accepting a payment.

* **Light client** - a client that downloads only a small part of the blockchain, allowing users of low-power or low-storage hardware like smartphones and laptops to maintain almost the same guarantee of security by sometimes selectively downloading small parts of the state without needing to spend megabytes of bandwidth and gigabytes of storage on full blockchain validation and maintenance.


### Blockchain Consensus

* **Proof-of-Work (PoW)**: is one method of proving consensus in a decentralised digital currency, requiring generated blocks to contain proof that the **miner** solved a computationally hard task. In layman's terms, it is a mathematical competition amongst miners to solve a puzzle. This is the most well known, widely used of blockchain consensus as highlighted through Bitcoin. Miners receive a reward for the generated block which is likely used to offset the high electricity cost used to solve the computations in the first place through mining a new block.

* **Proof-of-Stake (PoS)**: is an alternative method for proving consensus in a decentralised digital currency, requiring generated blocks to contain proof that the **validator** has access to a certain amount of coins before being accepted. In layman's terms, it is a shareholder competition based on connectivity to the network and random chance amongst peers. Validators receive a reward that follows a blockchain's supply model which is similar to an interest rate by common definition through forging a new block.


### Non-blockchain

* **PoC**: proof-of-concept, another name for a pre-launch release