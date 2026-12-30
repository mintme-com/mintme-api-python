# CreateRewardLinkRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**token** | **str** |  | 
**amount** | **str** | Up to 8 decimal places, excluding trailing zeros | 
**reference** | **str** |  | [optional] 

## Example

```python
from mintme_api.models.create_reward_link_request import CreateRewardLinkRequest

# TODO update the JSON string below
json = "{}"
# create an instance of CreateRewardLinkRequest from a JSON string
create_reward_link_request_instance = CreateRewardLinkRequest.from_json(json)
# print the JSON string representation of the object
print(CreateRewardLinkRequest.to_json())

# convert the object into a dict
create_reward_link_request_dict = create_reward_link_request_instance.to_dict()
# create an instance of CreateRewardLinkRequest from a dict
create_reward_link_request_from_dict = CreateRewardLinkRequest.from_dict(create_reward_link_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


