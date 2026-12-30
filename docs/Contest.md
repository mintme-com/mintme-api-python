# Contest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **int** |  | [optional] 
**token_name** | **str** |  | [optional] 
**title** | **str** |  | [optional] 
**slug** | **str** |  | [optional] 
**description** | **str** |  | [optional] 
**start** | **int** | Unix seconds | [optional] 
**end** | **int** | Unix seconds | [optional] 
**place_prizes** | **List[str]** |  | [optional] 
**participation_amount** | **str** |  | [optional] 
**participation_max_count** | **int** |  | [optional] 
**min_holding** | **str** |  | [optional] 
**repeat_weekly** | **bool** |  | [optional] 
**edition** | **int** |  | [optional] 
**pool** | **str** | Original prize pool in tokens | [optional] 
**frozen_amount** | **str** | Tokens still reserved | [optional] 
**status** | **str** |  | [optional] 
**paid_at** | **int** | Unix seconds | [optional] 

## Example

```python
from mintme_api.models.contest import Contest

# TODO update the JSON string below
json = "{}"
# create an instance of Contest from a JSON string
contest_instance = Contest.from_json(json)
# print the JSON string representation of the object
print(Contest.to_json())

# convert the object into a dict
contest_dict = contest_instance.to_dict()
# create an instance of Contest from a dict
contest_from_dict = Contest.from_dict(contest_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


