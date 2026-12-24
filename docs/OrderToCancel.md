# OrderToCancel


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **int** | Order ID | 
**base** | **str** | Base currency | 
**quote** | **str** | Quote currency | 

## Example

```python
from mintme_api.models.order_to_cancel import OrderToCancel

# TODO update the JSON string below
json = "{}"
# create an instance of OrderToCancel from a JSON string
order_to_cancel_instance = OrderToCancel.from_json(json)
# print the JSON string representation of the object
print(OrderToCancel.to_json())

# convert the object into a dict
order_to_cancel_dict = order_to_cancel_instance.to_dict()
# create an instance of OrderToCancel from a dict
order_to_cancel_from_dict = OrderToCancel.from_dict(order_to_cancel_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


