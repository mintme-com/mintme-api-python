# CreateSignupBonusRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**amount** | **str** | Total tokens to share, at least 0.01, up to 12 decimal places. Send decimal amounts as strings. | 
**participants** | **int** | Number of new accounts | 
**use_bonus_token** | **bool** | True for bonus tokens, which recipients cannot sell or withdraw. False for ordinary tokens. | 

## Example

```python
from mintme_api.models.create_signup_bonus_request import CreateSignupBonusRequest

# TODO update the JSON string below
json = "{}"
# create an instance of CreateSignupBonusRequest from a JSON string
create_signup_bonus_request_instance = CreateSignupBonusRequest.from_json(json)
# print the JSON string representation of the object
print(CreateSignupBonusRequest.to_json())

# convert the object into a dict
create_signup_bonus_request_dict = create_signup_bonus_request_instance.to_dict()
# create an instance of CreateSignupBonusRequest from a dict
create_signup_bonus_request_from_dict = CreateSignupBonusRequest.from_dict(create_signup_bonus_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


