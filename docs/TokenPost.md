# TokenPost


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**title** | **str** |  | 
**content** | **str** |  | 
**amount** | **str** | Tokens needed to read the post, 0 to 999999.9999. Up to four decimal places. Default 0. | 
**like_reward** | **str** | Tokens per like, 0 to 100. Up to four decimal places. Default 0. | 
**comment_reward** | **str** | Tokens per comment, 0 to 100. Up to four decimal places. Default 0. | 
**share_reward** | **str** | Tokens per share, 0 to 100. Up to four decimal places. Default 0. | 
**use_bonus_token** | **bool** | Pay rewards in bonus tokens instead of ordinary tokens. Default false. | 
**id** | **int** |  | 
**url** | **str** | Public link. This is null while the token is blocked or has no market. For older posts without a link, the next edit creates one. | 
**created_at** | **datetime** |  | 
**updated_at** | **datetime** |  | 
**likes** | **int** |  | 
**comments_count** | **int** |  | 
**warning** | **str** | After publishing or editing only. INSUFFICIENT_BALANCE means at least one reward costs more than your balance. NETWORK_UNAVAILABLE means the balance could not be checked. The post was saved in either case. | [optional] 

## Example

```python
from mintme_api.models.token_post import TokenPost

# TODO update the JSON string below
json = "{}"
# create an instance of TokenPost from a JSON string
token_post_instance = TokenPost.from_json(json)
# print the JSON string representation of the object
print(TokenPost.to_json())

# convert the object into a dict
token_post_dict = token_post_instance.to_dict()
# create an instance of TokenPost from a dict
token_post_from_dict = TokenPost.from_dict(token_post_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


