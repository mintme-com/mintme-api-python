# Airdrop


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **int** |  | 
**url** | **str** |  | 
**status** | **str** |  | 
**amount** | **str** | Total tokens offered | 
**claimed_amount** | **str** | Tokens already paid out | 
**participants** | **int** | Total places | 
**claimed_participants** | **float** | Places taken. A referral reward counts as half a place. | 
**end_date** | **int** | Saved end time in Unix seconds, or null for no time limit. | 
**use_bonus_token** | **bool** | Whether everyone receives bonus tokens | 
**tasks** | [**List[AirdropTasksInner]**](AirdropTasksInner.md) |  | 

## Example

```python
from mintme_api.models.airdrop import Airdrop

# TODO update the JSON string below
json = "{}"
# create an instance of Airdrop from a JSON string
airdrop_instance = Airdrop.from_json(json)
# print the JSON string representation of the object
print(Airdrop.to_json())

# convert the object into a dict
airdrop_dict = airdrop_instance.to_dict()
# create an instance of Airdrop from a dict
airdrop_from_dict = Airdrop.from_dict(airdrop_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


