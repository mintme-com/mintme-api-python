# SignedInUser


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **int** | Permanent account identifier | 
**nickname** | **str** |  | 
**avatar_url** | **str** |  | 
**profile_url** | **str** |  | 

## Example

```python
from mintme_api.models.signed_in_user import SignedInUser

# TODO update the JSON string below
json = "{}"
# create an instance of SignedInUser from a JSON string
signed_in_user_instance = SignedInUser.from_json(json)
# print the JSON string representation of the object
print(SignedInUser.to_json())

# convert the object into a dict
signed_in_user_dict = signed_in_user_instance.to_dict()
# create an instance of SignedInUser from a dict
signed_in_user_from_dict = SignedInUser.from_dict(signed_in_user_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


