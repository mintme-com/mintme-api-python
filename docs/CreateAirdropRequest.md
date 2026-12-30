# CreateAirdropRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**amount** | **str** | Total tokens, at least 0.01. Use a decimal string with up to 12 decimal places. | 
**participants** | **int** |  | 
**end_date** | **int** | Unix seconds. Omit or send zero or null for no time limit. Other times less than one hour away move to one hour from now. | [optional] 
**use_bonus_token** | **bool** | Pay bonus tokens instead of ordinary tokens. Unverified accounts always receive bonus tokens. | [optional] [default to False]
**tasks** | [**List[CreateAirdropRequestTasksInner]**](CreateAirdropRequestTasksInner.md) | Omit for no tasks. List each task once. youtubeSubscribe uses the token settings. | [optional] 

## Example

```python
from mintme_api.models.create_airdrop_request import CreateAirdropRequest

# TODO update the JSON string below
json = "{}"
# create an instance of CreateAirdropRequest from a JSON string
create_airdrop_request_instance = CreateAirdropRequest.from_json(json)
# print the JSON string representation of the object
print(CreateAirdropRequest.to_json())

# convert the object into a dict
create_airdrop_request_dict = create_airdrop_request_instance.to_dict()
# create an instance of CreateAirdropRequest from a dict
create_airdrop_request_from_dict = CreateAirdropRequest.from_dict(create_airdrop_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


