# RewardLink


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **int** |  | 
**token** | **str** |  | 
**amount** | **str** |  | 
**reference** | **str** |  | 
**status** | **str** |  | 
**link** | **str** |  | 
**created_at** | **int** |  | 
**claimed_at** | **int** |  | 
**cancelled_at** | **int** |  | 

## Example

```python
from mintme_api.models.reward_link import RewardLink

# TODO update the JSON string below
json = "{}"
# create an instance of RewardLink from a JSON string
reward_link_instance = RewardLink.from_json(json)
# print the JSON string representation of the object
print(RewardLink.to_json())

# convert the object into a dict
reward_link_dict = reward_link_instance.to_dict()
# create an instance of RewardLink from a dict
reward_link_from_dict = RewardLink.from_dict(reward_link_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


