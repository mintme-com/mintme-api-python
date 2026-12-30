# DeployTokenRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**blockchain** | **str** |  | 
**payment** | **str** | Mining spends confirmed hashes once instead of coins. Only available for a first launch on MINTME when freeByMining is true. | [optional] [default to 'balance']
**type** | **str** |  | [optional] [default to 'ordinary']
**market** | **str** | Price currency. Defaults to MINTME for ordinary tokens. | [optional] 
**released** | **int** | Percentage released immediately. After trading, use the saved starting percentage if the token already has a release schedule. | [optional] [default to 100]
**release_period** | **int** | Years to release the rest. Zero only for a full release. | [optional] [default to 0]

## Example

```python
from mintme_api.models.deploy_token_request import DeployTokenRequest

# TODO update the JSON string below
json = "{}"
# create an instance of DeployTokenRequest from a JSON string
deploy_token_request_instance = DeployTokenRequest.from_json(json)
# print the JSON string representation of the object
print(DeployTokenRequest.to_json())

# convert the object into a dict
deploy_token_request_dict = deploy_token_request_instance.to_dict()
# create an instance of DeployTokenRequest from a dict
deploy_token_request_from_dict = DeployTokenRequest.from_dict(deploy_token_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


