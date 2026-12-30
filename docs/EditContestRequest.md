# EditContestRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**description** | **str** |  | [optional] 
**end** | **int** | New deadline in Unix seconds, no earlier than the current one | [optional] 

## Example

```python
from mintme_api.models.edit_contest_request import EditContestRequest

# TODO update the JSON string below
json = "{}"
# create an instance of EditContestRequest from a JSON string
edit_contest_request_instance = EditContestRequest.from_json(json)
# print the JSON string representation of the object
print(EditContestRequest.to_json())

# convert the object into a dict
edit_contest_request_dict = edit_contest_request_instance.to_dict()
# create an instance of EditContestRequest from a dict
edit_contest_request_from_dict = EditContestRequest.from_dict(edit_contest_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


