# GetTokenDeployment503Response


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**costs_available** | **bool** |  | [optional] 
**message** | **str** |  | [optional] 
**error_code** | **str** |  | [optional] 

## Example

```python
from mintme_api.models.get_token_deployment503_response import GetTokenDeployment503Response

# TODO update the JSON string below
json = "{}"
# create an instance of GetTokenDeployment503Response from a JSON string
get_token_deployment503_response_instance = GetTokenDeployment503Response.from_json(json)
# print the JSON string representation of the object
print(GetTokenDeployment503Response.to_json())

# convert the object into a dict
get_token_deployment503_response_dict = get_token_deployment503_response_instance.to_dict()
# create an instance of GetTokenDeployment503Response from a dict
get_token_deployment503_response_from_dict = GetTokenDeployment503Response.from_dict(get_token_deployment503_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


