# ConfirmTokenWebsiteRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**url** | **str** | Website address without the filename. An empty string removes the website. | 

## Example

```python
from mintme_api.models.confirm_token_website_request import ConfirmTokenWebsiteRequest

# TODO update the JSON string below
json = "{}"
# create an instance of ConfirmTokenWebsiteRequest from a JSON string
confirm_token_website_request_instance = ConfirmTokenWebsiteRequest.from_json(json)
# print the JSON string representation of the object
print(ConfirmTokenWebsiteRequest.to_json())

# convert the object into a dict
confirm_token_website_request_dict = confirm_token_website_request_instance.to_dict()
# create an instance of ConfirmTokenWebsiteRequest from a dict
confirm_token_website_request_from_dict = ConfirmTokenWebsiteRequest.from_dict(confirm_token_website_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


