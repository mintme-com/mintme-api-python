# ListConversations200ResponseInner


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **int** |  | [optional] 
**participant** | **str** | The other person&#39;s nickname | [optional] 
**token** | **str** |  | [optional] 
**blocked** | **bool** | You blocked the other person | [optional] 
**unread_count** | **int** |  | [optional] 
**last_message** | [**PrivateMessage**](PrivateMessage.md) | Null if there are no messages | [optional] 

## Example

```python
from mintme_api.models.list_conversations200_response_inner import ListConversations200ResponseInner

# TODO update the JSON string below
json = "{}"
# create an instance of ListConversations200ResponseInner from a JSON string
list_conversations200_response_inner_instance = ListConversations200ResponseInner.from_json(json)
# print the JSON string representation of the object
print(ListConversations200ResponseInner.to_json())

# convert the object into a dict
list_conversations200_response_inner_dict = list_conversations200_response_inner_instance.to_dict()
# create an instance of ListConversations200ResponseInner from a dict
list_conversations200_response_inner_from_dict = ListConversations200ResponseInner.from_dict(list_conversations200_response_inner_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


