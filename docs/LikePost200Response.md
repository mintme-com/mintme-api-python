# LikePost200Response


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**liked** | **bool** |  | [optional] 
**funds_message** | **str** | Only when the owner needs to fund the reward | [optional] 

## Example

```python
from mintme_api.models.like_post200_response import LikePost200Response

# TODO update the JSON string below
json = "{}"
# create an instance of LikePost200Response from a JSON string
like_post200_response_instance = LikePost200Response.from_json(json)
# print the JSON string representation of the object
print(LikePost200Response.to_json())

# convert the object into a dict
like_post200_response_dict = like_post200_response_instance.to_dict()
# create an instance of LikePost200Response from a dict
like_post200_response_from_dict = LikePost200Response.from_dict(like_post200_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


