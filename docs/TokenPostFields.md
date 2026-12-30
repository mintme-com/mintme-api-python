# TokenPostFields


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**title** | **str** |  | [optional] 
**content** | **str** |  | [optional] 
**amount** | **str** | Tokens needed to read the post, 0 to 999999.9999. Up to four decimal places. Default 0. | [optional] 
**like_reward** | **str** | Tokens per like, 0 to 100. Up to four decimal places. Default 0. | [optional] 
**comment_reward** | **str** | Tokens per comment, 0 to 100. Up to four decimal places. Default 0. | [optional] 
**share_reward** | **str** | Tokens per share, 0 to 100. Up to four decimal places. Default 0. | [optional] 
**use_bonus_token** | **bool** | Pay rewards in bonus tokens instead of ordinary tokens. Default false. | [optional] 

## Example

```python
from mintme_api.models.token_post_fields import TokenPostFields

# TODO update the JSON string below
json = "{}"
# create an instance of TokenPostFields from a JSON string
token_post_fields_instance = TokenPostFields.from_json(json)
# print the JSON string representation of the object
print(TokenPostFields.to_json())

# convert the object into a dict
token_post_fields_dict = token_post_fields_instance.to_dict()
# create an instance of TokenPostFields from a dict
token_post_fields_from_dict = TokenPostFields.from_dict(token_post_fields_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


