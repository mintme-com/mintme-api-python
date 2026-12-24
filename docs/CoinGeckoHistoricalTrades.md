# CoinGeckoHistoricalTrades


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**buy** | [**List[CoinGeckoTrade]**](CoinGeckoTrade.md) |  | 
**sell** | [**List[CoinGeckoTrade]**](CoinGeckoTrade.md) |  | 

## Example

```python
from mintme_api.models.coin_gecko_historical_trades import CoinGeckoHistoricalTrades

# TODO update the JSON string below
json = "{}"
# create an instance of CoinGeckoHistoricalTrades from a JSON string
coin_gecko_historical_trades_instance = CoinGeckoHistoricalTrades.from_json(json)
# print the JSON string representation of the object
print(CoinGeckoHistoricalTrades.to_json())

# convert the object into a dict
coin_gecko_historical_trades_dict = coin_gecko_historical_trades_instance.to_dict()
# create an instance of CoinGeckoHistoricalTrades from a dict
coin_gecko_historical_trades_from_dict = CoinGeckoHistoricalTrades.from_dict(coin_gecko_historical_trades_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


