# CoinGeckoPair


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ticker_id** | **str** |  | 
**base** | **str** |  | 
**target** | **str** |  | 
**pool_id** | **str** |  | 

## Example

```python
from mintme_api.models.coin_gecko_pair import CoinGeckoPair

# TODO update the JSON string below
json = "{}"
# create an instance of CoinGeckoPair from a JSON string
coin_gecko_pair_instance = CoinGeckoPair.from_json(json)
# print the JSON string representation of the object
print(CoinGeckoPair.to_json())

# convert the object into a dict
coin_gecko_pair_dict = coin_gecko_pair_instance.to_dict()
# create an instance of CoinGeckoPair from a dict
coin_gecko_pair_from_dict = CoinGeckoPair.from_dict(coin_gecko_pair_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


