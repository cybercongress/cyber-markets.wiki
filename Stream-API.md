# Stream API

## Common

> * **{"get":"exchanges"}** - returns list of exchanges with supported pairs
> * **{"get":"pairs"}** - return list of pairs from all exchanges
> * **{"get":"pairs","tokens":["BTC","USD"]}** - return list of tokens with pairs where token is base or quote


## Trades

> * **{"subscribe":"trades"}** 
 subscribe for all tokens pairs from all supported exchanges
 
> * **{"subscribe":"trades","pairs":["BTC_ETH","ETH_USD"]}** 
 subscribe for given tokens pairs from all supported exchanges
 
> * **{"subscribe":"trades","exchanges":["Poloniex","HitBtc"]}** 
 subscribe for all tokens  from given exchanges
 
> * **{"subscribe":"trades","exchanges":["Poloniex","HitBtc"],"pairs":["BTC_ETH","ETH_USD"]}** 
subscribe for given tokens pairs from all supported exchanges

## Orders

> * **{"subscribe":"orders"}** 
 subscribe for all tokens pairs from all supported exchanges
 
> * **{"subscribe":"orders","pairs":["BTC_ETH","ETH_USD"]}** 
 subscribe for given tokens pairs from all supported exchanges
 
> * **{"subscribe":"orders","exchanges":["Poloniex","HitBtc"]}** 
 subscribe for all tokens  from given exchanges
 
> * **{"subscribe":"orders","exchanges":["Poloniex","HitBtc"],"pairs":["BTC_ETH","ETH_USD"]}** 
subscribe for given tokens pairs from all supported exchanges
