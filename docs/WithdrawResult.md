# WithdrawResult


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**message** | **str** |  | 

## Example

```python
from mintme_api.models.withdraw_result import WithdrawResult

# TODO update the JSON string below
json = "{}"
# create an instance of WithdrawResult from a JSON string
withdraw_result_instance = WithdrawResult.from_json(json)
# print the JSON string representation of the object
print(WithdrawResult.to_json())

# convert the object into a dict
withdraw_result_dict = withdraw_result_instance.to_dict()
# create an instance of WithdrawResult from a dict
withdraw_result_from_dict = WithdrawResult.from_dict(withdraw_result_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


