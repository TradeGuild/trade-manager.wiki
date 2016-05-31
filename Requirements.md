This project is intended to replace the outdated [bitcoin_exchanges](https://github.com/deginner/bitcoin_exchanges) library. The general intent will be the same: communicate with cryptocurrency exchanges, facilitating trading activity. Instead of a library, however, this project will create a more robust trade management system with dedicated services for each exchange, an SQL database, as well as some interfaces.

![Trade Manager overview](http://i.imgur.com/lvAclOw.jpg)

### MVP (v 0.1.0)

The MVP should provide manual exchange control using a Command Line Interface (CLI). The same commands should be available as are available in the [bitcoin_exchanges.exchange_util interface](https://github.com/deginner/bitcoin_exchanges/blob/master/bitcoin_exchanges/exchange_util.py).

General Structure:
 + [ ] Tickers cached in redis
 + [ ] Balances stored in sql db and redis
 + [ ] Configuration stored in sql db
 + [ ] commands sent via redis message channel
 + [ ] Responses read from redis or db (i.e. cached)

Commands:
 + [ ] cancel order
 + [ ] cancel orders
 + [ ] create order
 + [ ] get balance
 + [ ] get open orders
 + [ ] get orderbook
 + [ ] get ticker
 + [ ] get transaction history
 + [ ] get deposit address

Required Exchanges:
 + [ ] Bitfinex
 + [ ] Kraken
 + [ ] Poloniex

Required Interfaces:
 + [ ] CLI

### MVP Beta (v 0.1.x)

In this phase, we will write the first "bot" users, which will send automated commands to the trade manager. Emphasis will be to test with more users and at higher volumes. Document and fix bus, then repeat.

 + [ ] Bot example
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