# Bounty


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**title** | **str** |  | [optional] 
**description** | **str** |  | [optional] 
**price** | **str** | Tokens per person, from 0.0001 to 100000. Cannot be changed. | [optional] 
**quantity** | **int** | Total places, including paid participants. Leave at least one free place when editing. | [optional] 
**id** | **int** |  | [optional] 
**token** | **str** |  | [optional] 
**created_at** | **int** | Unix time in seconds | [optional] 
**url** | **str** | Where people can apply on the website | [optional] 

## Example

```python
from mintme_api.models.bounty import Bounty

# TODO update the JSON string below
json = "{}"
# create an instance of Bounty from a JSON string
bounty_instance = Bounty.from_json(json)
# print the JSON string representation of the object
print(Bounty.to_json())

# convert the object into a dict
bounty_dict = bounty_instance.to_dict()
# create an instance of Bounty from a dict
bounty_from_dict = Bounty.from_dict(bounty_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


