# BountyFields


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**title** | **str** |  | [optional] 
**description** | **str** |  | [optional] 
**price** | **str** | Tokens per person, from 0.0001 to 100000. Cannot be changed. | [optional] 
**quantity** | **int** | Total places, including paid participants. Leave at least one free place when editing. | [optional] 

## Example

```python
from mintme_api.models.bounty_fields import BountyFields

# TODO update the JSON string below
json = "{}"
# create an instance of BountyFields from a JSON string
bounty_fields_instance = BountyFields.from_json(json)
# print the JSON string representation of the object
print(BountyFields.to_json())

# convert the object into a dict
bounty_fields_dict = bounty_fields_instance.to_dict()
# create an instance of BountyFields from a dict
bounty_fields_from_dict = BountyFields.from_dict(bounty_fields_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


