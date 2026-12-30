# GetTokenPromotion200Response


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**active** | **bool** |  | [optional] 
**end_date** | **int** | Scheduled end in Unix seconds, even if stopped early, or null if none | [optional] 
**message** | **str** | Only for excluded token names: why promotion is unavailable or has stopped | [optional] 
**tariffs** | [**List[GetTokenPromotion200ResponseTariffsInner]**](GetTokenPromotion200ResponseTariffsInner.md) | Empty for excluded token names | [optional] 

## Example

```python
from mintme_api.models.get_token_promotion200_response import GetTokenPromotion200Response

# TODO update the JSON string below
json = "{}"
# create an instance of GetTokenPromotion200Response from a JSON string
get_token_promotion200_response_instance = GetTokenPromotion200Response.from_json(json)
# print the JSON string representation of the object
print(GetTokenPromotion200Response.to_json())

# convert the object into a dict
get_token_promotion200_response_dict = get_token_promotion200_response_instance.to_dict()
# create an instance of GetTokenPromotion200Response from a dict
get_token_promotion200_response_from_dict = GetTokenPromotion200Response.from_dict(get_token_promotion200_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


