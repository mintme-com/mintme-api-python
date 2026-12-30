# GetNotificationSettings200ResponseValue


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**website** | **bool** |  | 
**email** | **bool** |  | [optional] 

## Example

```python
from mintme_api.models.get_notification_settings200_response_value import GetNotificationSettings200ResponseValue

# TODO update the JSON string below
json = "{}"
# create an instance of GetNotificationSettings200ResponseValue from a JSON string
get_notification_settings200_response_value_instance = GetNotificationSettings200ResponseValue.from_json(json)
# print the JSON string representation of the object
print(GetNotificationSettings200ResponseValue.to_json())

# convert the object into a dict
get_notification_settings200_response_value_dict = get_notification_settings200_response_value_instance.to_dict()
# create an instance of GetNotificationSettings200ResponseValue from a dict
get_notification_settings200_response_value_from_dict = GetNotificationSettings200ResponseValue.from_dict(get_notification_settings200_response_value_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


