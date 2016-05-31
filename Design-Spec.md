# Overview

Trade-manager will communicate with cryptocurrency exchange APIs, and provide a stable and uniform interface for exchange users to manage their trading activities.

### HTTP API Clients

Each exchange provides an HTTP API, where REST-like requests can be made. Thankfully, our team has already completed the bulk of this work in the [bitcoin_exchanges](https://github.com/deginner/bitcoin_exchanges) library. These will need minor changes, like moving the configuration values from a python module to an SQL database. (See below)

### Redis

A redis server will be used for short-term memory usage, such as caching tickers, as well as relaying messages like commands.

##### Redis Command Interface

All commands from the CLI, API, or bots will be sent via a redis `command` channel. This channel will take a string command, and a single json encoded argument. This argument should be a list for normal arguments, and a dictionary for keyword arguments.

##### Memory Cache

To reduce HTTP requests and provide a uniform interface for querying live data like tickers, redis should be used as a memory cache. For instance, the tickers of each exchange and each market should be stored. Then when cross-market calculations need to be made, the required tickers can be pulled from the cache instead of making multiple HTTP requests. This could save seconds on common operations like calculating the USD value of an asset.

Data to cache:

 + [ ] Tickers for each exchange and market
 + [ ] Balances

##### Configuration

To allow configuration remotely and without restarting the services, config values should be read from an SQL database, which is monitored for changes.

 + [ ] Migrate bitcoin_exchanges configuration data to SQL table
 + [ ] Read configuration from SQL table
 + [ ] No hard-coded currency codes (move to DB)
 + [ ] Use SQL DB for nonces instead of mongo (BTC-E)