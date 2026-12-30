# ContestEntry


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **int** |  | [optional] 
**author** | **str** | Author nickname | [optional] 
**video_url** | **str** |  | [optional] 
**note** | **str** |  | [optional] 
**hearts** | **int** |  | [optional] 
**hidden** | **bool** |  | [optional] 
**prize_place** | **int** | Zero for participation or null for no award | [optional] 
**prize_amount** | **str** |  | [optional] 

## Example

```python
from mintme_api.models.contest_entry import ContestEntry

# TODO update the JSON string below
json = "{}"
# create an instance of ContestEntry from a JSON string
contest_entry_instance = ContestEntry.from_json(json)
# print the JSON string representation of the object
print(ContestEntry.to_json())

# convert the object into a dict
contest_entry_dict = contest_entry_instance.to_dict()
# create an instance of ContestEntry from a dict
contest_entry_from_dict = ContestEntry.from_dict(contest_entry_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


