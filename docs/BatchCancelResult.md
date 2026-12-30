# BatchCancelResult

Result of one cancellation of a batch

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**success** | **bool** |  | 
**order_id** | **int** | Null when the supplied order number is invalid | 
**parameter** | **str** | Name of the wrong parameter, when there is one | [optional] 
**message** | **str** |  | 
**error_code** | **str** | EXECUTION_UNKNOWN: the order may have been removed, check your active orders. NOT_PROCESSED: the cancellation was not sent at all. Other values: ACCESS_DENIED, INTERNAL_ERROR, INVALID_PARAMETER, MARKET_NOT_FOUND, ORDER_FAILED, ORDER_NOT_FOUND, TOKEN_NOT_DEPLOYED | 

## Example

```python
from mintme_api.models.batch_cancel_result import BatchCancelResult

# TODO update the JSON string below
json = "{}"
# create an instance of BatchCancelResult from a JSON string
batch_cancel_result_instance = BatchCancelResult.from_json(json)
# print the JSON string representation of the object
print(BatchCancelResult.to_json())

# convert the object into a dict
batch_cancel_result_dict = batch_cancel_result_instance.to_dict()
# create an instance of BatchCancelResult from a dict
batch_cancel_result_from_dict = BatchCancelResult.from_dict(batch_cancel_result_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


