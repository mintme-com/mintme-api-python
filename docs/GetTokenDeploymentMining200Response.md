# GetTokenDeploymentMining200Response


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**enabled** | **bool** |  | [optional] 
**script_url** | **str** |  | [optional] 
**site_key** | **str** |  | [optional] 
**user** | **str** |  | [optional] 
**needed** | **int** |  | [optional] 
**confirmed** | **int** |  | [optional] 

## Example

```python
from mintme_api.models.get_token_deployment_mining200_response import GetTokenDeploymentMining200Response

# TODO update the JSON string below
json = "{}"
# create an instance of GetTokenDeploymentMining200Response from a JSON string
get_token_deployment_mining200_response_instance = GetTokenDeploymentMining200Response.from_json(json)
# print the JSON string representation of the object
print(GetTokenDeploymentMining200Response.to_json())

# convert the object into a dict
get_token_deployment_mining200_response_dict = get_token_deployment_mining200_response_instance.to_dict()
# create an instance of GetTokenDeploymentMining200Response from a dict
get_token_deployment_mining200_response_from_dict = GetTokenDeploymentMining200Response.from_dict(get_token_deployment_mining200_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


