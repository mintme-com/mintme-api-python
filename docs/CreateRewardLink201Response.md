# CreateRewardLink201Response


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **int** |  | [optional] 
**token** | **str** |  | [optional] 
**amount** | **str** |  | [optional] 
**reference** | **str** |  | [optional] 
**status** | **str** |  | [optional] 
**link** | **str** |  | [optional] 
**created_at** | **int** |  | [optional] 
**claimed_at** | **int** |  | [optional] 
**cancelled_at** | **int** |  | [optional] 

## Example

```python
from mintme_api.models.create_reward_link201_response import CreateRewardLink201Response

# TODO update the JSON string below
json = "{}"
# create an instance of CreateRewardLink201Response from a JSON string
create_reward_link201_response_instance = CreateRewardLink201Response.from_json(json)
# print the JSON string representation of the object
print(CreateRewardLink201Response.to_json())

# convert the object into a dict
create_reward_link201_response_dict = create_reward_link201_response_instance.to_dict()
# create an instance of CreateRewardLink201Response from a dict
create_reward_link201_response_from_dict = CreateRewardLink201Response.from_dict(create_reward_link201_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


