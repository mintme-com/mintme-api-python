# CreateContestRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**title** | **str** |  | 
**description** | **str** |  | [optional] 
**start** | **int** | Unix seconds. Omit or send a past time to start now. | [optional] 
**end** | **int** | Unix seconds, after the start and in the future | 
**prizes** | **List[str]** | First place first. Each prize must not exceed the previous one. | [optional] 
**participation_amount** | **str** | Tokens per participation prize. Set participationMaxCount too. | [optional] 
**participation_max_count** | **int** |  | [optional] [default to 0]
**min_holding** | **str** | Tokens required to enter. Omit to allow everyone. | [optional] 
**repeat_weekly** | **bool** | Start another week at the deadline if you can fund it. | [optional] [default to False]

## Example

```python
from mintme_api.models.create_contest_request import CreateContestRequest

# TODO update the JSON string below
json = "{}"
# create an instance of CreateContestRequest from a JSON string
create_contest_request_instance = CreateContestRequest.from_json(json)
# print the JSON string representation of the object
print(CreateContestRequest.to_json())

# convert the object into a dict
create_contest_request_dict = create_contest_request_instance.to_dict()
# create an instance of CreateContestRequest from a dict
create_contest_request_from_dict = CreateContestRequest.from_dict(create_contest_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


