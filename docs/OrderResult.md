# OrderResult

HTTP 200 also covers orders that were not placed: check result.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**result** | **int** | 1 - placed, 2 - failed (it may still have been placed when the trading engine did not answer in time: check your orders before trying again), 3 - insufficient balance, 11 - amount too small, 12 - not enough orders to trade with | 
**order_id** | **int** |  | 
**message** | **str** |  | 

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


