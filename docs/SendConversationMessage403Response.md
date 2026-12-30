# SendConversationMessage403Response


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**code** | **int** | Usually the HTTP status code. Not present in every answer. | [optional] 
**message** | **str** |  | [optional] 
**error** | **str** |  | [optional] 
**error_code** | **str** | Stable name of the error, for example INVALID_PARAMETER. Not present in every answer. | [optional] 
**parameter** | **str** | Name of the wrong or missing parameter, when there is one | [optional] 
**required_amount** | **str** |  | [optional] 
**token** | **str** |  | [optional] 

## Example

```python
from mintme_api.models.send_conversation_message403_response import SendConversationMessage403Response

# TODO update the JSON string below
json = "{}"
# create an instance of SendConversationMessage403Response from a JSON string
send_conversation_message403_response_instance = SendConversationMessage403Response.from_json(json)
# print the JSON string representation of the object
print(SendConversationMessage403Response.to_json())

# convert the object into a dict
send_conversation_message403_response_dict = send_conversation_message403_response_instance.to_dict()
# create an instance of SendConversationMessage403Response from a dict
send_conversation_message403_response_from_dict = SendConversationMessage403Response.from_dict(send_conversation_message403_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


