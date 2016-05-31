This project is intended to replace the outdated [bitcoin_exchanges](https://github.com/deginner/bitcoin_exchanges) library. The general intent will be the same: communicate with cryptocurrency exchanges, facilitating trading activity. Instead of a library, however, this project will create a more robust trade management system with dedicated services for each exchange, an SQL database, as well as some interfaces.

[Trade Manager overview](http://i.imgur.com/lvAclOw.jpg)

### MVP

The MVP should provide manual exchange control using a Command Line Interface (CLI). The same commands should be available as are available in the [bitcoin_exchanges.exchange_util interface]https://github.com/deginner/bitcoin_exchanges/blob/master/bitcoin_exchanges/exchange_util.py().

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
