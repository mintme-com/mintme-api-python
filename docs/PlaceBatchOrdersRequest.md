# PlaceBatchOrdersRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**orders** | [**List[OrderRequest]**](OrderRequest.md) | Array of orders to be placed | 

## Example

```python
from mintme_api.models.place_batch_orders_request import PlaceBatchOrdersRequest

# TODO update the JSON string below
json = "{}"
# create an instance of PlaceBatchOrdersRequest from a JSON string
place_batch_orders_request_instance = PlaceBatchOrdersRequest.from_json(json)
# print the JSON string representation of the object
print(PlaceBatchOrdersRequest.to_json())

# convert the object into a dict
place_batch_orders_request_dict = place_batch_orders_request_instance.to_dict()
# create an instance of PlaceBatchOrdersRequest from a dict
place_batch_orders_request_from_dict = PlaceBatchOrdersRequest.from_dict(place_batch_orders_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


