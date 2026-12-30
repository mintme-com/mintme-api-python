# BountyApplicant


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**person_id** | **int** | Identifies one application through acceptance and payment. Older participants have negative IDs. | [optional] 
**nickname** | **str** |  | [optional] 
**note** | **str** |  | [optional] 
**state** | **str** |  | [optional] 
**created_at** | **int** | Time of application or acceptance in Unix seconds | [optional] 

## Example

```python
from mintme_api.models.bounty_applicant import BountyApplicant

# TODO update the JSON string below
json = "{}"
# create an instance of BountyApplicant from a JSON string
bounty_applicant_instance = BountyApplicant.from_json(json)
# print the JSON string representation of the object
print(BountyApplicant.to_json())

# convert the object into a dict
bounty_applicant_dict = bounty_applicant_instance.to_dict()
# create an instance of BountyApplicant from a dict
bounty_applicant_from_dict = BountyApplicant.from_dict(bounty_applicant_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


