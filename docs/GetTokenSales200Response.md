# GetTokenSales200Response


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**trades** | [**List[GetTokenSales200ResponseTradesInner]**](GetTokenSales200ResponseTradesInner.md) |  | [optional] 
**totals** | **Dict[str, Dict[str, GetTokenSales200ResponseTotalsValueValue]]** | By coin, then sell and buy | [optional] 

## Example

```python
from mintme_api.models.get_token_sales200_response import GetTokenSales200Response

# TODO update the JSON string below
json = "{}"
# create an instance of GetTokenSales200Response from a JSON string
get_token_sales200_response_instance = GetTokenSales200Response.from_json(json)
# print the JSON string representation of the object
print(GetTokenSales200Response.to_json())

# convert the object into a dict
get_token_sales200_response_dict = get_token_sales200_response_instance.to_dict()
# create an instance of GetTokenSales200Response from a dict
get_token_sales200_response_from_dict = GetTokenSales200Response.from_dict(get_token_sales200_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


