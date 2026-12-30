# TokenVoteOptionsInner


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **int** |  | 
**title** | **str** |  | 
**image_url** | **str** |  | 
**voters** | **int** | People who chose this answer | 
**tokens** | **str** | Sum of their token balances when they voted | 

## Example

```python
from mintme_api.models.token_vote_options_inner import TokenVoteOptionsInner

# TODO update the JSON string below
json = "{}"
# create an instance of TokenVoteOptionsInner from a JSON string
token_vote_options_inner_instance = TokenVoteOptionsInner.from_json(json)
# print the JSON string representation of the object
print(TokenVoteOptionsInner.to_json())

# convert the object into a dict
token_vote_options_inner_dict = token_vote_options_inner_instance.to_dict()
# create an instance of TokenVoteOptionsInner from a dict
token_vote_options_inner_from_dict = TokenVoteOptionsInner.from_dict(token_vote_options_inner_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


