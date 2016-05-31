This project is intended to replace the outdated [bitcoin_exchanges](https://github.com/deginner/bitcoin_exchanges) library. The general intent will be the same: communicate with cryptocurrency exchanges, facilitating trading activity. Instead of a library, however, this project will create a more robust trade management system with dedicated services for each exchange, an SQL database, as well as some interfaces.

![Trade Manager Overview](http://i.imgur.com/MjiVpns.jpg)

 + [ ] Create and manage orders
 + [ ] Get and cache public market data like orderbooks and tickers
 + [ ] Get and cache private data like balances and trade history
 + [ ] Make all commands and data available via CLI, API, and web app

The Exchange Manager services will provide dedicated and organized communication with exchanges. Redis and SQL caches will optimize performance of the exchange managers, as well as allow stable configuration and commands by a variety of interfaces.

Eventually, a full suite of interfaces is planned for this project: CLI, API, and web app. They will be developed in that order.