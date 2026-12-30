# CreateAirdropRequestTasksInner


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | **str** |  | 
**data** | **str** | Required URL for visitExternalUrl. Omit otherwise. | [optional] 

## Example

```python
from mintme_api.models.create_airdrop_request_tasks_inner import CreateAirdropRequestTasksInner

# TODO update the JSON string below
json = "{}"
# create an instance of CreateAirdropRequestTasksInner from a JSON string
create_airdrop_request_tasks_inner_instance = CreateAirdropRequestTasksInner.from_json(json)
# print the JSON string representation of the object
print(CreateAirdropRequestTasksInner.to_json())

# convert the object into a dict
create_airdrop_request_tasks_inner_dict = create_airdrop_request_tasks_inner_instance.to_dict()
# create an instance of CreateAirdropRequestTasksInner from a dict
create_airdrop_request_tasks_inner_from_dict = CreateAirdropRequestTasksInner.from_dict(create_airdrop_request_tasks_inner_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


