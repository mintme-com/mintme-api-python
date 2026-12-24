# CoinGeckoTicker


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ticker_id** | **str** |  | 
**base_currency** | **str** |  | 
**target_currency** | **str** |  | 
**pool_id** | **str** |  | 
**last_price** | **str** |  | 
**base_volume** | **str** |  | 
**target_volume** | **str** |  | 
**bid** | **str** |  | 
**ask** | **str** |  | 
**high** | **str** |  | 
**low** | **str** |  | 

## Example

```python
from mintme_api.models.coin_gecko_ticker import CoinGeckoTicker

# TODO update the JSON string below
json = "{}"
# create an instance of CoinGeckoTicker from a JSON string
coin_gecko_ticker_instance = CoinGeckoTicker.from_json(json)
# print the JSON string representation of the object
print(CoinGeckoTicker.to_json())

# convert the object into a dict
coin_gecko_ticker_dict = coin_gecko_ticker_instance.to_dict()
# create an instance of CoinGeckoTicker from a dict
coin_gecko_ticker_from_dict = CoinGeckoTicker.from_dict(coin_gecko_ticker_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


