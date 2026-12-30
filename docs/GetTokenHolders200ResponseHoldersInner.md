# GetTokenHolders200ResponseHoldersInner


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**nickname** | **str** |  | 
**profile_url** | **str** |  | 
**amount** | **str** |  | 

## Example

```python
from mintme_api.models.get_token_holders200_response_holders_inner import GetTokenHolders200ResponseHoldersInner

# TODO update the JSON string below
json = "{}"
# create an instance of GetTokenHolders200ResponseHoldersInner from a JSON string
get_token_holders200_response_holders_inner_instance = GetTokenHolders200ResponseHoldersInner.from_json(json)
# print the JSON string representation of the object
print(GetTokenHolders200ResponseHoldersInner.to_json())

# convert the object into a dict
get_token_holders200_response_holders_inner_dict = get_token_holders200_response_holders_inner_instance.to_dict()
# create an instance of GetTokenHolders200ResponseHoldersInner from a dict
get_token_holders200_response_holders_inner_from_dict = GetTokenHolders200ResponseHoldersInner.from_dict(get_token_holders200_response_holders_inner_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


