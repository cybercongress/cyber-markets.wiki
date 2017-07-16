# Exchanges support

## Exchange trades support

| exchange  | transport | realtime | gaps | new pairs | heartbeat  |
|-----------|:---------:|:--------:|:----:|:---------:|:----------:|
| Poloniex  |   ws-raw  |     y    |   n  |     y     |      n     |
| Bitfinex  |   ws-raw  |     y    |   n  |     n     |      n     |
| HitBtc    |   ws-raw  |     n    |   n  |     n     |      n     |
| Bittrex   |           |          |      |           |            |
| Kraken    |           |          |      |           |            |
| Bitstamp  | ws-pusher |          |      |           |            |
| BTC-E     | ws-pusher |          |      |           |            |
| Liqui     |           |          |      |           |            |
| Bitshares |           |          |      |           |            |


Where columns mean next:

* **_transport_** - transport used to supply data
* **_realtime_** - realtime data flow
* **_gaps_** - support for reducing history gaps caused by connectivity problems
* **_new pairs_** - automatic subscribe on new tokens pairs added to exchange
* **_heartbeat_** - whether live monitoring is enabled
