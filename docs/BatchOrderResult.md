# BatchOrderResult

Result of one order of a batch

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**success** | **bool** |  | 
**result** | **int** | 1 - placed, 2 - failed, 3 - insufficient balance, 11 - amount too small, 12 - not enough orders to trade with. A market order of which only a part was filled also has 1: check status. | 
**order_id** | **int** |  | 
**message** | **str** |  | 
**error_code** | **str** | EXECUTION_UNKNOWN: the order may have been placed, check your active orders and balance before you send it again. NOT_PROCESSED: the order was not sent at all. NOT_ENOUGH_ORDERS: nothing of a market order could be filled, so all of it was cancelled. Other values: ACCESS_DENIED, AMOUNT_TOO_SMALL, INSUFFICIENT_BALANCE, INTERNAL_ERROR, INVALID_PARAMETER, MARKET_NOT_FOUND, ORDER_FAILED, ORDER_LIMIT_EXCEEDED, PHONE_VERIFICATION_REQUIRED, PRICE_CHANGED, TOKEN_NOT_DEPLOYED, TOO_MANY_ACTIVE_ORDERS, TRADING_DISABLED | 
**status** | **str** | Only for a placed market order, except on bonding curve markets. filled: all of it. cancelled: a part was filled and the rest was cancelled. partially_filled or open: we could not confirm that the rest was cancelled, so it may still be open: check the order and cancel it. | [optional] 
**filled_amount** | **str** | Amount bought or sold, in the same coin or token as amountInput. Present together with status. | [optional] 
**remaining_amount** | **str** | Amount not bought or sold, in the same coin or token as amountInput. Present together with status. When you buy a token, the fee is set aside first, so the two amounts together are lower than amountInput. | [optional] 
**parameter** | **str** | Name of the wrong parameter, when there is one | [optional] 

## Example

```python
from mintme_api.models.batch_order_result import BatchOrderResult

# TODO update the JSON string below
json = "{}"
# create an instance of BatchOrderResult from a JSON string
batch_order_result_instance = BatchOrderResult.from_json(json)
# print the JSON string representation of the object
print(BatchOrderResult.to_json())

# convert the object into a dict
batch_order_result_dict = batch_order_result_instance.to_dict()
# create an instance of BatchOrderResult from a dict
batch_order_result_from_dict = BatchOrderResult.from_dict(batch_order_result_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


