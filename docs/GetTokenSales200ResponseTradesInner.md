# GetTokenSales200ResponseTradesInner


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**timestamp** | **int** | Unix seconds | [optional] 
**side** | **str** |  | [optional] 
**amount** | **str** | Tokens traded | [optional] 
**price** | **str** |  | [optional] 
**value** | **str** |  | [optional] 
**fee** | **str** |  | [optional] 
**coin** | **str** |  | [optional] 
**estimated** | **bool** | True when the value or fee was estimated for an older wallet sale. Without a saved payout, net proceeds are also an estimate. | [optional] 

## Example

```python
from mintme_api.models.get_token_sales200_response_trades_inner import GetTokenSales200ResponseTradesInner

# TODO update the JSON string below
json = "{}"
# create an instance of GetTokenSales200ResponseTradesInner from a JSON string
get_token_sales200_response_trades_inner_instance = GetTokenSales200ResponseTradesInner.from_json(json)
# print the JSON string representation of the object
print(GetTokenSales200ResponseTradesInner.to_json())

# convert the object into a dict
get_token_sales200_response_trades_inner_dict = get_token_sales200_response_trades_inner_instance.to_dict()
# create an instance of GetTokenSales200ResponseTradesInner from a dict
get_token_sales200_response_trades_inner_from_dict = GetTokenSales200ResponseTradesInner.from_dict(get_token_sales200_response_trades_inner_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


