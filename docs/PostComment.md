# PostComment


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **int** |  | 
**author** | [**PostCommentAuthor**](PostCommentAuthor.md) |  | 
**content** | **str** |  | 
**created_at** | **datetime** |  | 
**like_count** | **int** |  | 
**liked** | **bool** | Whether you like this comment | 
**url** | **str** |  | 
**funds_message** | **str** | Only on creation when the owner needs to fund the reward | [optional] 

## Example

```python
from mintme_api.models.post_comment import PostComment

# TODO update the JSON string below
json = "{}"
# create an instance of PostComment from a JSON string
post_comment_instance = PostComment.from_json(json)
# print the JSON string representation of the object
print(PostComment.to_json())

# convert the object into a dict
post_comment_dict = post_comment_instance.to_dict()
# create an instance of PostComment from a dict
post_comment_from_dict = PostComment.from_dict(post_comment_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


