# RewardReservationFailure


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **int** |  | 
**token** | **str** |  | 
**amount** | **str** |  | 
**reference** | **str** |  | 
**status** | **str** |  | 
**link** | **str** |  | 
**created_at** | **int** |  | 
**claimed_at** | **int** |  | 
**cancelled_at** | **int** |  | 
**message** | **str** |  | 
**error_code** | **str** |  | 

## Example

```python
from mintme_api.models.reward_reservation_failure import RewardReservationFailure

# TODO update the JSON string below
json = "{}"
# create an instance of RewardReservationFailure from a JSON string
reward_reservation_failure_instance = RewardReservationFailure.from_json(json)
# print the JSON string representation of the object
print(RewardReservationFailure.to_json())

# convert the object into a dict
reward_reservation_failure_dict = reward_reservation_failure_instance.to_dict()
# create an instance of RewardReservationFailure from a dict
reward_reservation_failure_from_dict = RewardReservationFailure.from_dict(reward_reservation_failure_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


