# MarketStatus


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**base** | [**Currency**](Currency.md) |  | 
**open_price** | **str** |  | 
**last_price** | **str** |  | 
**change_percentage** | **str** |  | 
**day_volume** | **str** |  | 
**buy_depth** | **str** |  | 
**quote** | [**Currency**](Currency.md) |  | 

## Example

```python
from mintme_api.models.market_status import MarketStatus

# TODO update the JSON string below
json = "{}"
# create an instance of MarketStatus from a JSON string
market_status_instance = MarketStatus.from_json(json)
# print the JSON string representation of the object
print(MarketStatus.to_json())

# convert the object into a dict
market_status_dict = market_status_instance.to_dict()
# create an instance of MarketStatus from a dict
market_status_from_dict = MarketStatus.from_dict(market_status_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


