# RewardReservationFailureOneOf


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**message** | **str** |  | 
**error_code** | **str** |  | 

## Example

```python
from mintme_api.models.reward_reservation_failure_one_of import RewardReservationFailureOneOf

# TODO update the JSON string below
json = "{}"
# create an instance of RewardReservationFailureOneOf from a JSON string
reward_reservation_failure_one_of_instance = RewardReservationFailureOneOf.from_json(json)
# print the JSON string representation of the object
print(RewardReservationFailureOneOf.to_json())

# convert the object into a dict
reward_reservation_failure_one_of_dict = reward_reservation_failure_one_of_instance.to_dict()
# create an instance of RewardReservationFailureOneOf from a dict
reward_reservation_failure_one_of_from_dict = RewardReservationFailureOneOf.from_dict(reward_reservation_failure_one_of_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


