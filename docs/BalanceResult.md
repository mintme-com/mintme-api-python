# BalanceResult


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**bonus** | **str** | Tokens only | [optional] 
**available** | **str** | Free to use | 
**freeze** | **str** | Held in active orders | 

## Example

```python
from mintme_api.models.balance_result import BalanceResult

# TODO update the JSON string below
json = "{}"
# create an instance of BalanceResult from a JSON string
balance_result_instance = BalanceResult.from_json(json)
# print the JSON string representation of the object
print(BalanceResult.to_json())

# convert the object into a dict
balance_result_dict = balance_result_instance.to_dict()
# create an instance of BalanceResult from a dict
balance_result_from_dict = BalanceResult.from_dict(balance_result_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


