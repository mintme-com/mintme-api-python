# TransactionType


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type_code** | **str** |  | 

## Example

```python
from mintme_api.models.transaction_type import TransactionType

# TODO update the JSON string below
json = "{}"
# create an instance of TransactionType from a JSON string
transaction_type_instance = TransactionType.from_json(json)
# print the JSON string representation of the object
print(TransactionType.to_json())

# convert the object into a dict
transaction_type_dict = transaction_type_instance.to_dict()
# create an instance of TransactionType from a dict
transaction_type_from_dict = TransactionType.from_dict(transaction_type_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


