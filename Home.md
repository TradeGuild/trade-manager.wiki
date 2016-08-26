Welcome to the trade-manager wiki!

The best place to start learning about trade-manager is to read the [Requirements](https://github.com/deginner/trade-manager/wiki/Requirements), [Functional Spec](https://github.com/deginner/trade-manager/wiki/Functional-Spec), and [Design Spec](https://github.com/deginner/trade-manager/wiki/Design-Spec).

![Trade Manager overview](http://i.imgur.com/lvAclOw.jpg)

# Roadmap

### MVP (v 0.1.0)

The MVP should provide manual exchange control using a Command Line Interface (CLI). The same commands should be available as are available in the [bitcoin_exchanges.exchange_util interface](https://github.com/deginner/bitcoin_exchanges/blob/master/bitcoin_exchanges/exchange_util.py).

General Structure:
 + [x] Tickers cached in redis
 + [x] Balances stored in sql db
 + [x] Configuration stored in sql db and/or redis
 + [x] commands sent via redis message channel
 + [x] Responses read from redis or db (i.e. cached)

Commands:
 + [x] cancel order
 + [x] cancel orders
 + [x] create order
 + [x] get balance
 + [x] get open orders
 + [ ] get orderbook
 + [x] get ticker
 + [x] get transaction history
 + [x] get deposit address

Required Exchanges:
 + [x] Bitfinex
 + [x] Kraken
 + [x] Poloniex

Required Interfaces:
 + [x] CLI

### MVP Beta (v 0.1.x)

In this phase, we will write the first "bot" users, which will send automated commands to the trade manager. Emphasis will be to test with more users and at higher volumes. Document and fix bus, then repeat.

 + [x] Bot example
 + [ ] Stress tests

### Service (v 0.2.x)

By adding an API, the trade manager will become a publicly accessible service. Using the [bitjws](https://github.com/deginner/bitjws) authentication method, the accounts will remain secure, while users can control and configure their trade managers on the go or from other programs. The API is expected to implement the same commands and features as the CLI, with appropriate security choices for each.

 + [ ] Bitjws API
 + [ ] sockjs API
 + [ ] Public API Documentation

### Administration

Finally, an administration UI can be added, if so desired. This will probably be a JS app which uses bitjws and the APIs to relay commands and configuration details.

 + [ ] User Interface as web or native app
 + [ ] Store bitjws keys locally and use secure API to interact