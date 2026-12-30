# DeployToken409Response


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**code** | **int** | Usually the HTTP status code. Not present in every answer. | [optional] 
**message** | **str** |  | [optional] 
**error** | **str** |  | [optional] 
**error_code** | **str** | Stable name of the error, for example INVALID_PARAMETER. Not present in every answer. | [optional] 
**parameter** | **str** | Name of the wrong or missing parameter, when there is one | [optional] 
**missing** | **int** | Additional confirmed hashes needed | [optional] 

## Example

```python
from mintme_api.models.deploy_token409_response import DeployToken409Response

# TODO update the JSON string below
json = "{}"
# create an instance of DeployToken409Response from a JSON string
deploy_token409_response_instance = DeployToken409Response.from_json(json)
# print the JSON string representation of the object
print(DeployToken409Response.to_json())

# convert the object into a dict
deploy_token409_response_dict = deploy_token409_response_instance.to_dict()
# create an instance of DeployToken409Response from a dict
deploy_token409_response_from_dict = DeployToken409Response.from_dict(deploy_token409_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


