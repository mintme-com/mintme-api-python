# GetTokenSales200ResponseTotalsValueValue


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**amount** | **str** |  | [optional] 
**value** | **str** |  | [optional] 
**fee** | **str** |  | [optional] 
**net** | **str** |  | [optional] 
**estimated** | **bool** | True if any trade in this total is estimated, even on another page. | [optional] 

## Example

```python
from mintme_api.models.get_token_sales200_response_totals_value_value import GetTokenSales200ResponseTotalsValueValue

# TODO update the JSON string below
json = "{}"
# create an instance of GetTokenSales200ResponseTotalsValueValue from a JSON string
get_token_sales200_response_totals_value_value_instance = GetTokenSales200ResponseTotalsValueValue.from_json(json)
# print the JSON string representation of the object
print(GetTokenSales200ResponseTotalsValueValue.to_json())

# convert the object into a dict
get_token_sales200_response_totals_value_value_dict = get_token_sales200_response_totals_value_value_instance.to_dict()
# create an instance of GetTokenSales200ResponseTotalsValueValue from a dict
get_token_sales200_response_totals_value_value_from_dict = GetTokenSales200ResponseTotalsValueValue.from_dict(get_token_sales200_response_totals_value_value_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


