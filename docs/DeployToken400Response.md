# DeployToken400Response


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**code** | **int** | Usually the HTTP status code. Not present in every answer. | [optional] 
**message** | **str** |  | [optional] 
**error** | **str** |  | [optional] 
**error_code** | **str** | Stable name of the error, for example INVALID_PARAMETER. Not present in every answer. | [optional] 
**parameter** | **str** | Name of the wrong or missing parameter, when there is one | [optional] 
**mining_url** | **str** | GET free mining details here if the balance is too low and mining is available. | [optional] 

## Example

```python
from mintme_api.models.deploy_token400_response import DeployToken400Response

# TODO update the JSON string below
json = "{}"
# create an instance of DeployToken400Response from a JSON string
deploy_token400_response_instance = DeployToken400Response.from_json(json)
# print the JSON string representation of the object
print(DeployToken400Response.to_json())

# convert the object into a dict
deploy_token400_response_dict = deploy_token400_response_instance.to_dict()
# create an instance of DeployToken400Response from a dict
deploy_token400_response_from_dict = DeployToken400Response.from_dict(deploy_token400_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


