# CreateTokenRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** | English letters, digits and spaces. It cannot start with 0x, be a protected name or belong to an active or launched token. Spaces at both ends are removed and several spaces in a row become one. | 
**description** | **str** | Text shown on the token page and in its first post | 

## Example

```python
from mintme_api.models.create_token_request import CreateTokenRequest

# TODO update the JSON string below
json = "{}"
# create an instance of CreateTokenRequest from a JSON string
create_token_request_instance = CreateTokenRequest.from_json(json)
# print the JSON string representation of the object
print(CreateTokenRequest.to_json())

# convert the object into a dict
create_token_request_dict = create_token_request_instance.to_dict()
# create an instance of CreateTokenRequest from a dict
create_token_request_from_dict = CreateTokenRequest.from_dict(create_token_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


