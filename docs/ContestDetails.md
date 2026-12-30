# ContestDetails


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
**prize_fee** | **str** | MINTME per paid prize | [optional] 
**fee** | **str** | Total MINTME charged | [optional] 
**entries** | [**List[ContestEntry]**](ContestEntry.md) |  | [optional] 

## Example

```python
from mintme_api.models.contest_details import ContestDetails

# TODO update the JSON string below
json = "{}"
# create an instance of ContestDetails from a JSON string
contest_details_instance = ContestDetails.from_json(json)
# print the JSON string representation of the object
print(ContestDetails.to_json())

# convert the object into a dict
contest_details_dict = contest_details_instance.to_dict()
# create an instance of ContestDetails from a dict
contest_details_from_dict = ContestDetails.from_dict(contest_details_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


