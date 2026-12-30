# DeployToken202Response


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**status** | **str** |  | [optional] 
**blockchain** | **str** |  | [optional] 

## Example

```python
from mintme_api.models.deploy_token202_response import DeployToken202Response

# TODO update the JSON string below
json = "{}"
# create an instance of DeployToken202Response from a JSON string
deploy_token202_response_instance = DeployToken202Response.from_json(json)
# print the JSON string representation of the object
print(DeployToken202Response.to_json())

# convert the object into a dict
deploy_token202_response_dict = deploy_token202_response_instance.to_dict()
# create an instance of DeployToken202Response from a dict
deploy_token202_response_from_dict = DeployToken202Response.from_dict(deploy_token202_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


