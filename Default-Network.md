NEMPay allows compiling apps that use NEM's MAINNET or TESTNET by changing a line of code.

## Changing the network 

1. Open [`src/app/`](https://github.com/dgarcia360/NEMPay/tree/master/src/app) and open [`app.component.ts`](https://github.com/dgarcia360/NEMPay/blob/master/src/app/app.component.ts).

```
    constructor(...) {
         NEMLibrary.bootstrap(NetworkTypes.TEST_NET);
         ...
    }
```

2. Replace the network type if you want to use **MAINNET**:

`NEMLibrary.bootstrap(NetworkTypes.MAIN_NET);`