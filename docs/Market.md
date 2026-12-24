# Market


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**base** | [**Currency**](Currency.md) |  | 
**quote** | [**Currency**](Currency.md) |  | 

## Example

```python
from mintme_api.models.market import Market

# TODO update the JSON string below
json = "{}"
# create an instance of Market from a JSON string
market_instance = Market.from_json(json)
# print the JSON string representation of the object
print(Market.to_json())

# convert the object into a dict
market_dict = market_instance.to_dict()
# create an instance of Market from a dict
market_from_dict = Market.from_dict(market_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


