# TokenVote


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **int** |  | 
**token** | **str** |  | 
**title** | **str** |  | 
**description** | **str** |  | 
**url** | **str** | Page where holders can vote | 
**created_at** | **datetime** |  | 
**end_date** | **datetime** |  | 
**open** | **bool** | False after the vote ends | 
**options** | [**List[TokenVoteOptionsInner]**](TokenVoteOptionsInner.md) |  | 

## Example

```python
from mintme_api.models.token_vote import TokenVote

# TODO update the JSON string below
json = "{}"
# create an instance of TokenVote from a JSON string
token_vote_instance = TokenVote.from_json(json)
# print the JSON string representation of the object
print(TokenVote.to_json())

# convert the object into a dict
token_vote_dict = token_vote_instance.to_dict()
# create an instance of TokenVote from a dict
token_vote_from_dict = TokenVote.from_dict(token_vote_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


