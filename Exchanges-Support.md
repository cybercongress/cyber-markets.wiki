# Exchanges support

## Trades

| exchange  | transport | realtime | gaps | new pairs | heartbeat  |
|-----------|:---------:|:--------:|:----:|:---------:|:----------:|
| Bitfinex  |   ws-raw  |     y    |   n  |     n     |      n     |
| BitHumb   |           |          |      |           |            |
| Bittrex   |           |          |      |           |            |
| GDAX      |           |          |      |           |            |
| Poloniex  |   ws-raw  |     y    |   n  |     n     |      n     |
| Coinone   |           |          |      |           |            |
| Binance   |           |          |      |           |            |
| Bitstamp  | ws-pusher |     y    |   n  |     n     |      n     |
| Kraken    |           |          |      |           |            |
| HitBtc    |   ws-raw  |     n    |   n  |     y     |      n     |
| EtherDelta|           |          |      |           |            |
| Liqui     |           |          |      |           |            |
| [Ox](https://github.com/0xProject/standard-relayer-api/blob/master/README.md)        |           |          |      |           |            |
| [Loopring](http://docs.loopring.org/English/projects/protocol/)  |           |          |      |           |            |
| Ripple    |           |          |      |           |            |
| Stellar   |           |          |      |           |            |
| BitShares |           |          |      |           |            |
| YoBit     |           |          |      |           |            |
| Livecoin  |           |          |      |           |            |
| Cryptopia |           |          |      |           |            |
| Golos     |           |          |      |           |            |

Where columns mean next:

* **transport** - transport used to supply data
* **realtime** - realtime data flow
* **gaps** - support for reducing history gaps caused by connectivity problems
* **new pairs** - automatic subscribe on new tokens pairs added to exchange
* **heartbeat** - whether live monitoring is enabled
