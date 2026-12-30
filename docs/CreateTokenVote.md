# CreateTokenVote


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**title** | **str** |  | 
**description** | **str** |  | 
**end_date** | **datetime** | No more than three months ahead. The site gives holders at least one hour to vote. | 
**options** | [**List[CreateTokenVoteOptionsInner]**](CreateTokenVoteOptionsInner.md) | Give each answer a different title. | 

## Example

```python
from mintme_api.models.create_token_vote import CreateTokenVote

# TODO update the JSON string below
json = "{}"
# create an instance of CreateTokenVote from a JSON string
create_token_vote_instance = CreateTokenVote.from_json(json)
# print the JSON string representation of the object
print(CreateTokenVote.to_json())

# convert the object into a dict
create_token_vote_dict = create_token_vote_instance.to_dict()
# create an instance of CreateTokenVote from a dict
create_token_vote_from_dict = CreateTokenVote.from_dict(create_token_vote_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


