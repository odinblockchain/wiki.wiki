# [MessengerPrototype](/odinblockchain/wiki/wiki/Messenger-Prototype-Webapp) :: [Module](/odinblockchain/wiki/wiki/Messenger-Prototype-Webapp#prototype-modules) :: Wallet

## Wallet.Overview
The Wallet module is a core module within this MessengerPrototype application. This prototype wallet initialises with two Addresses and one sample Transaction. All payment requests are routed to the Wallet Service where authorisation must granted by the user to confirm the transaction.

## Wallet.Services

### WalletService
#### Methods
```
WalletService.fetchWallet$() : Observable
// Observable and will return the active wallet
// used within the MessengerPrototype application.

WalletService.sendTransaction$(sendTo: String, amount: Number) : Observable
// Observable and will return true if the transaction is valid
// and is confirmed by the user via a Confirmation Modal.
// Returns false if the transaction is rejected.
```

#### Models
```
Wallet = {
  (Address[]) addresses: [], // A collection of Addresses
  (Transaction[]) transactions: [] // A collection of Transactions
}

Address = {
  (String) label: '', // A custom label for this address
  (Number) balance: 0, // The balance for this address
}

Transaction = {
  (String) fromPublicKey: '', // The public key of the sender
  (String) toPublicKey: '', // The public key of the recipient
  (Number) amount: 0, // The amount sent in the transaction
}
```