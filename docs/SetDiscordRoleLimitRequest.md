# SetDiscordRoleLimitRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**required_balance** | **str** | Whole tokens from 1 to 1000000 | 

## Example

```python
from mintme_api.models.set_discord_role_limit_request import SetDiscordRoleLimitRequest

# TODO update the JSON string below
json = "{}"
# create an instance of SetDiscordRoleLimitRequest from a JSON string
set_discord_role_limit_request_instance = SetDiscordRoleLimitRequest.from_json(json)
# print the JSON string representation of the object
print(SetDiscordRoleLimitRequest.to_json())

# convert the object into a dict
set_discord_role_limit_request_dict = set_discord_role_limit_request_instance.to_dict()
# create an instance of SetDiscordRoleLimitRequest from a dict
set_discord_role_limit_request_from_dict = SetDiscordRoleLimitRequest.from_dict(set_discord_role_limit_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


