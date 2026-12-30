# ConfirmTokenWebsite200Response


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**verified** | **bool** |  | [optional] 
**message** | **str** |  | [optional] 

## Example

```python
from mintme_api.models.confirm_token_website200_response import ConfirmTokenWebsite200Response

# TODO update the JSON string below
json = "{}"
# create an instance of ConfirmTokenWebsite200Response from a JSON string
confirm_token_website200_response_instance = ConfirmTokenWebsite200Response.from_json(json)
# print the JSON string representation of the object
print(ConfirmTokenWebsite200Response.to_json())

# convert the object into a dict
confirm_token_website200_response_dict = confirm_token_website200_response_instance.to_dict()
# create an instance of ConfirmTokenWebsite200Response from a dict
confirm_token_website200_response_from_dict = ConfirmTokenWebsite200Response.from_dict(confirm_token_website200_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


