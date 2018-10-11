## Send and receive Messages

We can send a message through the `Messaging` module, we just need to provide a destination address and the message itself:

```javascript
const messaging = connection.getMessaging();
messaging.sendMessage('9egHejbV2z1p1Luy2mER4BXsaHbyM67LdaLrUoJ9YSFRGCw1XPC', 'Test message')
  .subscribe(
    response => console.log(`Your message was succesfully submitted: ${JSON.stringify(response)}`),
    error => console.log(`Sorry, something went wrong: ${JSON.stringify(error)}`)
  );
```

To read the messages sent to your address you can subscribe via the `getMessages` method, this will give you the old and new messages:

```javascript
const messaging = connection.getMessaging();
messaging.getMessages().subscribe(message => console.log(message));
```

## Send and receive Application Messages

Similar to the common messages but instead of providing a destination address we provide an application id, a set of destination addresses, a payload and if it'll be encrypted or not:

```javascript
const messaging = connection.getMessaging();
messaging.sendApplicationMessage(
  'test-app-id',
  ['9egJPK7zk2LhPok8VM4noAwVGGS7LKtvTYGJvtF41wrwZAMxjKj', '9hFccFfB3Y3A7gToBcD3b9y1ZRnoZfSdHTWVdRPCn3zpKSoVubf'],
  'testPayload',
  true
).subscribe(
  response => console.log(`Your application message was succesfully submitted: ${JSON.stringify(response)}`),
  error => console.log(`Sorry, something went wrong: ${JSON.stringify(error)}`)
);
```

> The payload can be anything from a plain String to a JsonObject.

To read the application messages we need to provide the application id:

```javascript
const messaging = connection.getMessaging();
messaging.getApplicationMessages('test-app-id').subscribe(message => console.log(message));
```