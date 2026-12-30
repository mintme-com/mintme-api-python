# OrderResult

HTTP 200 also covers orders that were not placed: check result.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**result** | **int** | 1 - placed, 2 - failed, 3 - insufficient balance, 11 - amount too small, 12 - not enough orders to trade with. A market order of which only a part was filled also has 1: check status. | 
**order_id** | **int** |  | 
**message** | **str** |  | 
**error_code** | **str** | Only when the order was not placed. EXECUTION_UNKNOWN means that it may have been placed: check your active orders and balance before you send it again. NOT_ENOUGH_ORDERS: nothing of a market order could be filled, so all of it was cancelled. | [optional] 
**status** | **str** | Only for a placed market order, except on bonding curve markets. filled: all of it. cancelled: a part was filled and the rest was cancelled. partially_filled or open: we could not confirm that the rest was cancelled, so it may still be open: check the order and cancel it. | [optional] 
**filled_amount** | **str** | Amount bought or sold, in the same coin or token as amountInput. Present together with status. | [optional] 
**remaining_amount** | **str** | Amount not bought or sold, in the same coin or token as amountInput. Present together with status. When you buy a token, the fee is set aside first, so the two amounts together are lower than amountInput. | [optional] 

## Example

```python
from mintme_api.models.order_result import OrderResult

# TODO update the JSON string below
json = "{}"
# create an instance of OrderResult from a JSON string
order_result_instance = OrderResult.from_json(json)
# print the JSON string representation of the object
print(OrderResult.to_json())

# convert the object into a dict
order_result_dict = order_result_instance.to_dict()
# create an instance of OrderResult from a dict
order_result_from_dict = OrderResult.from_dict(order_result_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


