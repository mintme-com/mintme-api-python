# GetTokenDeployment200Response


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**status** | **str** |  | [optional] 
**blockchain** | **str** |  | [optional] 
**address** | **str** | Contract address once deployed | [optional] 
**markets** | **List[str]** |  | [optional] 
**blockchains** | [**List[GetTokenDeployment200ResponseBlockchainsInner]**](GetTokenDeployment200ResponseBlockchainsInner.md) |  | [optional] 

## Example

```python
from mintme_api.models.get_token_deployment200_response import GetTokenDeployment200Response

# TODO update the JSON string below
json = "{}"
# create an instance of GetTokenDeployment200Response from a JSON string
get_token_deployment200_response_instance = GetTokenDeployment200Response.from_json(json)
# print the JSON string representation of the object
print(GetTokenDeployment200Response.to_json())

# convert the object into a dict
get_token_deployment200_response_dict = get_token_deployment200_response_instance.to_dict()
# create an instance of GetTokenDeployment200Response from a dict
get_token_deployment200_response_from_dict = GetTokenDeployment200Response.from_dict(get_token_deployment200_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


