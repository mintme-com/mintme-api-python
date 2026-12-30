# ErrorResponse

Check errorCode in your program: its values do not change. The text can change; it is in message or, for some endpoints, in error.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**code** | **int** | Usually the HTTP status code. Not present in every answer. | [optional] 
**message** | **str** |  | [optional] 
**error** | **str** |  | [optional] 
**error_code** | **str** | Stable name of the error, for example INVALID_PARAMETER. Not present in every answer. | [optional] 
**parameter** | **str** | Name of the wrong or missing parameter, when there is one | [optional] 

## Example

```python
from mintme_api.models.error_response import ErrorResponse

# TODO update the JSON string below
json = "{}"
# create an instance of ErrorResponse from a JSON string
error_response_instance = ErrorResponse.from_json(json)
# print the JSON string representation of the object
print(ErrorResponse.to_json())

# convert the object into a dict
error_response_dict = error_response_instance.to_dict()
# create an instance of ErrorResponse from a dict
error_response_from_dict = ErrorResponse.from_dict(error_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


