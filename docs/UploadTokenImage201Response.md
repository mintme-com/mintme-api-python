# UploadTokenImage201Response


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**purpose** | **str** |  | 
**url** | **str** |  | 

## Example

```python
from mintme_api.models.upload_token_image201_response import UploadTokenImage201Response

# TODO update the JSON string below
json = "{}"
# create an instance of UploadTokenImage201Response from a JSON string
upload_token_image201_response_instance = UploadTokenImage201Response.from_json(json)
# print the JSON string representation of the object
print(UploadTokenImage201Response.to_json())

# convert the object into a dict
upload_token_image201_response_dict = upload_token_image201_response_instance.to_dict()
# create an instance of UploadTokenImage201Response from a dict
upload_token_image201_response_from_dict = UploadTokenImage201Response.from_dict(upload_token_image201_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


