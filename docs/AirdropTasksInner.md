# AirdropTasksInner


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | **str** |  | [optional] 
**data** | **str** | Saved URL, YouTube channel ID or null for a task without data. | [optional] 

## Example

```python
from mintme_api.models.airdrop_tasks_inner import AirdropTasksInner

# TODO update the JSON string below
json = "{}"
# create an instance of AirdropTasksInner from a JSON string
airdrop_tasks_inner_instance = AirdropTasksInner.from_json(json)
# print the JSON string representation of the object
print(AirdropTasksInner.to_json())

# convert the object into a dict
airdrop_tasks_inner_dict = airdrop_tasks_inner_instance.to_dict()
# create an instance of AirdropTasksInner from a dict
airdrop_tasks_inner_from_dict = AirdropTasksInner.from_dict(airdrop_tasks_inner_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


