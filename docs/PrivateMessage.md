# PrivateMessage


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **int** |  | 
**sender** | **str** | Sender&#39;s nickname | 
**body** | **str** |  | 
**created_at** | **int** | Unix time in seconds | 

## Example

```python
from mintme_api.models.private_message import PrivateMessage

# TODO update the JSON string below
json = "{}"
# create an instance of PrivateMessage from a JSON string
private_message_instance = PrivateMessage.from_json(json)
# print the JSON string representation of the object
print(PrivateMessage.to_json())

# convert the object into a dict
private_message_dict = private_message_instance.to_dict()
# create an instance of PrivateMessage from a dict
private_message_from_dict = PrivateMessage.from_dict(private_message_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


