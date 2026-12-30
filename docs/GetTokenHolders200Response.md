# GetTokenHolders200Response


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**total** | **int** | Number of matching holders across all pages | 
**holders** | [**List[GetTokenHolders200ResponseHoldersInner]**](GetTokenHolders200ResponseHoldersInner.md) |  | 

## Example

```python
from mintme_api.models.get_token_holders200_response import GetTokenHolders200Response

# TODO update the JSON string below
json = "{}"
# create an instance of GetTokenHolders200Response from a JSON string
get_token_holders200_response_instance = GetTokenHolders200Response.from_json(json)
# print the JSON string representation of the object
print(GetTokenHolders200Response.to_json())

# convert the object into a dict
get_token_holders200_response_dict = get_token_holders200_response_instance.to_dict()
# create an instance of GetTokenHolders200Response from a dict
get_token_holders200_response_from_dict = GetTokenHolders200Response.from_dict(get_token_holders200_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


