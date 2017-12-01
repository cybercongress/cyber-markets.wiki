# Supported Exchanges

| exchange  | transport | realtime | gaps | new pairs | heartbeat  |   trades   |   orders   |
|-----------|:---------:|:--------:|:----:|:---------:|:----------:|:----------:|:----------:|
| Bitfinex  |   ws-raw  |     y    |   n  |     n     |      n     |      y     |      y     |
| GDAX      |   ws-raw  |     y    |   n  |     n     |      n     |      y     |      y     |
| Poloniex  |   ws-raw  |     y    |   n  |     n     |      n     |      y     |      y     |
| Bitstamp  | ws-pusher |     y    |   n  |     n     |      n     |      y     |      y     |
| HitBtc    |   ws-raw  |     y    |   n  |     y     |      n     |      y     |      y     |
| EtherDelta|    sc     |     y    |   n  |     y     |      n     |      y     |      y     |

Where columns mean next:

* **transport** - transport used to supply data
* **realtime** - realtime data flow
* **gaps** - support for reducing history gaps caused by connectivity problems
* **new pairs** - automatic subscribe on new tokens pairs added to exchange
* **heartbeat** - whether live monitoring is enabled

# Support roadmap

| exchange  | transport | realtime | gaps | new pairs | heartbeat  |   trades   |   orders   |
|-----------|:---------:|:--------:|:----:|:---------:|:----------:|:----------:|:----------:|
| BitHumb   |           |          |      |           |            |            |            |
| Bittrex   |           |          |      |           |            |            |            |
| Kraken    |           |          |      |           |            |            |            |
| Coinone   |           |          |      |           |            |            |            |
| Binance   |           |          |      |           |            |            |            |
| [Ox](https://github.com/0xProject/standard-relayer-api/blob/master/README.md)        |           |          |      |           |            |            |
| [Loopring](http://docs.loopring.org/English/projects/protocol/)  |           |          |      |           |            |            |
| Ripple    |           |          |      |           |            |            |            |
| Stellar   |           |          |      |           |            |            |            |
| BitShares |           |          |      |           |            |            |            |
| Golos     |           |          |      |           |            |            |            |
| Steeem    |           |          |      |           |            |            |            |
| Liqui     |           |          |      |           |            |            |            |
| YoBit     |           |          |      |           |            |            |            |
| Livecoin  |           |          |      |           |            |            |            |
| Cryptopia |           |          |      |           |            |            |            |

Order means priority



