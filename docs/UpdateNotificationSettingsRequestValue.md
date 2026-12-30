# UpdateNotificationSettingsRequestValue


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**website** | **bool** |  | [optional] 
**email** | **bool** |  | [optional] 

## Example

```python
from mintme_api.models.update_notification_settings_request_value import UpdateNotificationSettingsRequestValue

# TODO update the JSON string below
json = "{}"
# create an instance of UpdateNotificationSettingsRequestValue from a JSON string
update_notification_settings_request_value_instance = UpdateNotificationSettingsRequestValue.from_json(json)
# print the JSON string representation of the object
print(UpdateNotificationSettingsRequestValue.to_json())

# convert the object into a dict
update_notification_settings_request_value_dict = update_notification_settings_request_value_instance.to_dict()
# create an instance of UpdateNotificationSettingsRequestValue from a dict
update_notification_settings_request_value_from_dict = UpdateNotificationSettingsRequestValue.from_dict(update_notification_settings_request_value_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


