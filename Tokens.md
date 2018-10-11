## Send and receive Tokens on the Ledger

We can send tokens on the ledger through an instance of the `Wallet` module, it’s necessary to provide a recipient, an asset, the quantity we want to send and an optional message:

```javascript
const wallet = connection.getWallet();
wallet.sendTransaction('9egHejbV2z1p1Luy2mER4BXsaHbyM67LdaLrUoJ9YSFRGCw1XPC', 'TEST', 0.0002, 'Test message')
  .subscribe(
    response => console.log(`Your transaction was succesfully submitted: ${JSON.stringify(response)}`),
    error => console.log(`Sorry, something went wrong: ${JSON.stringify(error)}`)
  );
```

In order to get all the old and new transactions we can subscribe to the `getTransactions` method:

```javascript
const wallet = connection.getWallet();
wallet.getTransactions().subscribe(transaction => console.log(transaction));
```
