## Get Started

**NOTE:** Is higly recommended to use [NVM](https://github.com/creationix/nvm)

1. Make sure you have NodeJS 8 installed

```
$ nvm install v8
$ nvm use v8
```
  
2. Add the library to your project with the following command using `npm` or `yarn`

```
$ npm install --save radixdlt-js-lite
```

```
$ yarn add radixdlt-js-lite
```

## Register your App

Import the main functions to your project:

```javascript
import { registerApp, connectApp } from ‘radixdlt-js-lite’;
```

Or in node:

```javascript
const { registerApp, connectApp } = require('radixdlt-js-lite');
```

Register your App and accept the petition on the desktop wallet:

```javascript
const name = 'Cashgrab';
const description = 'Takes all your money, I don\'t even know why you would accept this';
const permissions = [
  'address',
  'balance',
  'send_transactions',
  'send_messages',
  'send_application_messages',
  'transactions',
  'messages',
  'application_messages'
];

registerApp(name, description, permissions)
  .then(connection => {
    ...
  })
  .catch(error => {
    console.log(`Error while registering your app: ${JSON.stringify(error)}`);
  });
```

> This will provide the library with a valid token that will be sent to the wallet in every request.

## Re-connect your App

To re-connect again with a valid token that hasn't expired yet:

```javascript
connectApp(token)
  .then(connection => {
    ...
  })
  .catch(error => {
    console.log(`Error while re-using a token: ${JSON.stringify(error)}`);
  });
```

## Get Address

To get your wallet address:

```javascript
connection.getAddress.subscribe(address => console.log(address));
```

## Get Balance

Get an instance of the `Wallet` module and subscribe to the `getBalance` method:

```javascript
const wallet = connection.getWallet();
wallet.getBalance().subscribe(balance => console.log(balance));
```