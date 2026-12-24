# CancelledOrder


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**message** | **str** |  | 
**order_id** | **int** |  | 

## Example

```python
from mintme_api.models.cancelled_order import CancelledOrder

# TODO update the JSON string below
json = "{}"
# create an instance of CancelledOrder from a JSON string
cancelled_order_instance = CancelledOrder.from_json(json)
# print the JSON string representation of the object
print(CancelledOrder.to_json())

# convert the object into a dict
cancelled_order_dict = cancelled_order_instance.to_dict()
# create an instance of CancelledOrder from a dict
cancelled_order_from_dict = CancelledOrder.from_dict(cancelled_order_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


