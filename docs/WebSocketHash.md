# WebSocketHash


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**hash** | **str** |  | 

## Example

```python
from mintme_api.models.web_socket_hash import WebSocketHash

# TODO update the JSON string below
json = "{}"
# create an instance of WebSocketHash from a JSON string
web_socket_hash_instance = WebSocketHash.from_json(json)
# print the JSON string representation of the object
print(WebSocketHash.to_json())

# convert the object into a dict
web_socket_hash_dict = web_socket_hash_instance.to_dict()
# create an instance of WebSocketHash from a dict
web_socket_hash_from_dict = WebSocketHash.from_dict(web_socket_hash_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


