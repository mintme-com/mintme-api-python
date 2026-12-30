# SignupBonus


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**link** | **str** |  | 
**amount_per_person** | **str** | Tokens for each new account | 
**total_participants** | **int** | Original number of places, unknown for older links | 
**remaining_participants** | **int** | Places still available | 
**locked_amount** | **str** | Tokens still reserved for new people | 
**use_bonus_token** | **bool** | True for bonus tokens, which recipients cannot sell or withdraw. False for ordinary tokens. | 

## Example

```python
from mintme_api.models.signup_bonus import SignupBonus

# TODO update the JSON string below
json = "{}"
# create an instance of SignupBonus from a JSON string
signup_bonus_instance = SignupBonus.from_json(json)
# print the JSON string representation of the object
print(SignupBonus.to_json())

# convert the object into a dict
signup_bonus_dict = signup_bonus_instance.to_dict()
# create an instance of SignupBonus from a dict
signup_bonus_from_dict = SignupBonus.from_dict(signup_bonus_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


