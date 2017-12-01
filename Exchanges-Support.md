# Supported exchanges

| exchange  | transport | realtime | gaps | new pairs | heartbeat  |   trades   |   orders   |
|-----------|:---------:|:--------:|:----:|:---------:|:----------:|:----------:|:----------:|
| Bitfinex  |   ws-raw  |     y    |   n  |     n     |      n     |            |            |
| GDAX      |           |          |      |           |            |            |            |
| Poloniex  |   ws-raw  |     y    |   n  |     n     |      n     |            |            |
| Bitstamp  | ws-pusher |     y    |   n  |     n     |      n     |            |            |
| HitBtc    |   ws-raw  |     n    |   n  |     y     |      n     |            |            |
| EtherDelta|           |          |      |           |            |            |            |

# Exchanges to implement

| exchange  | transport | realtime | gaps | new pairs | heartbeat  |   trades   |   orders   |
|-----------|:---------:|:--------:|:----:|:---------:|:----------:|:----------:|:----------:|
| BitHumb   |           |          |      |           |            |            |            |
| Bittrex   |           |          |      |           |            |            |            |
| Coinone   |           |          |      |           |            |            |            |
| Binance   |           |          |      |           |            |            |            |
| Kraken    |           |          |      |           |            |            |            |
| [Ox](https://github.com/0xProject/standard-relayer-api/blob/master/README.md)        |           |          |      |           |            |            |            |
| [Loopring](http://docs.loopring.org/English/projects/protocol/)  |           |          |      |           |            |            |            |
| Ripple    |           |          |      |           |            |            |            |
| Stellar   |           |          |      |           |            |            |            |
| BitShares |           |          |      |           |            |            |            |
| Golos     |           |          |      |           |            |            |            |
| Steem     |           |          |      |           |            |            |            |
| Liqui     |           |          |      |           |            |            |            |
| YoBit     |           |          |      |           |            |            |            |
| Livecoin  |           |          |      |           |            |            |            |
| Cryptopia |           |          |      |           |            |            |            |

Exchanges ordered in accordance with implementation priority

Where columns mean next:

* **transport** - transport used to supply data
* **realtime** - realtime data flow
* **gaps** - support for reducing history gaps caused by connectivity problems
* **new pairs** - automatic subscribe on new tokens pairs added to exchange
* **heartbeat** - whether live monitoring is enabled
