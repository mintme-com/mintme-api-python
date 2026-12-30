# PostCommentAuthor


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**nickname** | **str** |  | 
**url** | **str** |  | 

## Example

```python
from mintme_api.models.post_comment_author import PostCommentAuthor

# TODO update the JSON string below
json = "{}"
# create an instance of PostCommentAuthor from a JSON string
post_comment_author_instance = PostCommentAuthor.from_json(json)
# print the JSON string representation of the object
print(PostCommentAuthor.to_json())

# convert the object into a dict
post_comment_author_dict = post_comment_author_instance.to_dict()
# create an instance of PostCommentAuthor from a dict
post_comment_author_from_dict = PostCommentAuthor.from_dict(post_comment_author_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


