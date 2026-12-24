# CancelBatchOrdersRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**orders** | [**List[OrderToCancel]**](OrderToCancel.md) | Array of orders to remove | 

## Example

```python
from mintme_api.models.cancel_batch_orders_request import CancelBatchOrdersRequest

# TODO update the JSON string below
json = "{}"
# create an instance of CancelBatchOrdersRequest from a JSON string
cancel_batch_orders_request_instance = CancelBatchOrdersRequest.from_json(json)
# print the JSON string representation of the object
print(CancelBatchOrdersRequest.to_json())

# convert the object into a dict
cancel_batch_orders_request_dict = cancel_batch_orders_request_instance.to_dict()
# create an instance of CancelBatchOrdersRequest from a dict
cancel_batch_orders_request_from_dict = CancelBatchOrdersRequest.from_dict(cancel_batch_orders_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


