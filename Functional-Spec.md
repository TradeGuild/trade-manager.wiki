# Overview

Trade-manager will communicate with cryptocurrency exchange APIs, and provide a stable and uniform interface for exchange users to manage their trading activities.

### HTTP API Clients

Each exchange provides an HTTP API, where REST-like requests can be made. Thankfully, our team has already completed the bulk of this work in the [bitcoin_exchanges](https://github.com/deginner/bitcoin_exchanges) library. This library includes an [interface](https://github.com/deginner/bitcoin_exchanges/blob/master/bitcoin_exchanges/exchange_util.py) that the exchanges need to conform to, which defines the output requirements. The commands to implement are:

 + [ ] cancel order
 + [ ] cancel orders
 + [ ] create order
 + [ ] get balance
 + [ ] get open orders
 + [ ] get orderbook
 + [ ] get ticker
 + [ ] get transaction history
 + [ ] get deposit address

##### Redis Command Interface

Each of the above commands will be available either by sending a command over Redis or by reading the desired data directly out of the redis or SQL data store.

### Command Line Interface (CLI)

The command line interface will allow manual access to the commands describe above via the Redis Command Interface.

### API

By adding an API, the trade manager will become a publicly accessible service. Using the [bitjws](https://github.com/deginner/bitjws) authentication method, the accounts will remain secure, while users can control and configure their trade managers on the go or from other programs. The API is expected to implement the same commands and features as the CLI, with appropriate security choices for each.
