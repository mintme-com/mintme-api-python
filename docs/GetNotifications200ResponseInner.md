# GetNotifications200ResponseInner


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | Notification number as text. Pass it unchanged as after. | 
**type** | **str** |  | 
**var_date** | **datetime** |  | 
**read** | **bool** | Read on the website or via the API | 
**text** | **str** | Plain English text | 
**url** | **str** | Page to open, or null for an announcement without a link | 

## Example

```python
from mintme_api.models.get_notifications200_response_inner import GetNotifications200ResponseInner

# TODO update the JSON string below
json = "{}"
# create an instance of GetNotifications200ResponseInner from a JSON string
get_notifications200_response_inner_instance = GetNotifications200ResponseInner.from_json(json)
# print the JSON string representation of the object
print(GetNotifications200ResponseInner.to_json())

# convert the object into a dict
get_notifications200_response_inner_dict = get_notifications200_response_inner_instance.to_dict()
# create an instance of GetNotifications200ResponseInner from a dict
get_notifications200_response_inner_from_dict = GetNotifications200ResponseInner.from_dict(get_notifications200_response_inner_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


