# CoinGeckoTrade


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**trade_id** | **int** |  | 
**price** | **str** |  | 
**base_volume** | **str** |  | 
**target_volume** | **str** |  | 
**trade_timestamp** | **int** |  | 
**type** | **str** |  | 

## Example

```python
from mintme_api.models.coin_gecko_trade import CoinGeckoTrade

# TODO update the JSON string below
json = "{}"
# create an instance of CoinGeckoTrade from a JSON string
coin_gecko_trade_instance = CoinGeckoTrade.from_json(json)
# print the JSON string representation of the object
print(CoinGeckoTrade.to_json())

# convert the object into a dict
coin_gecko_trade_dict = coin_gecko_trade_instance.to_dict()
# create an instance of CoinGeckoTrade from a dict
coin_gecko_trade_from_dict = CoinGeckoTrade.from_dict(coin_gecko_trade_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


