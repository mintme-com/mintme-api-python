# WithdrawRefused


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**message** | **str** |  | 
**error_code** | **str** |  | 

## Example

```python
from mintme_api.models.withdraw_refused import WithdrawRefused

# TODO update the JSON string below
json = "{}"
# create an instance of WithdrawRefused from a JSON string
withdraw_refused_instance = WithdrawRefused.from_json(json)
# print the JSON string representation of the object
print(WithdrawRefused.to_json())

# convert the object into a dict
withdraw_refused_dict = withdraw_refused_instance.to_dict()
# create an instance of WithdrawRefused from a dict
withdraw_refused_from_dict = WithdrawRefused.from_dict(withdraw_refused_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


