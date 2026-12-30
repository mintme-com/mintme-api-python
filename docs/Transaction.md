# Transaction


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**var_date** | **datetime** |  | 
**hash** | **str** |  | [optional] 
**blockchain** | [**Currency**](Currency.md) |  | [optional] 
**amount** | **str** |  | 
**fee** | **str** |  | [optional] 
**tradable** | [**Currency**](Currency.md) |  | [optional] 
**status** | [**TransactionStatus**](TransactionStatus.md) |  | 
**type** | [**TransactionType**](TransactionType.md) |  | 
**is_bonus** | **bool** |  | 
**address** | **str** | Receiving address | 
**fee_currency** | **str** |  | [optional] 

## Example

```python
from mintme_api.models.transaction import Transaction

# TODO update the JSON string below
json = "{}"
# create an instance of Transaction from a JSON string
transaction_instance = Transaction.from_json(json)
# print the JSON string representation of the object
print(Transaction.to_json())

# convert the object into a dict
transaction_dict = transaction_instance.to_dict()
# create an instance of Transaction from a dict
transaction_from_dict = Transaction.from_dict(transaction_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


