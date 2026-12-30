# SetDiscordRoleLimit200Response


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**role_id** | **str** |  | [optional] 
**required_balance** | **str** |  | [optional] 

## Example

```python
from mintme_api.models.set_discord_role_limit200_response import SetDiscordRoleLimit200Response

# TODO update the JSON string below
json = "{}"
# create an instance of SetDiscordRoleLimit200Response from a JSON string
set_discord_role_limit200_response_instance = SetDiscordRoleLimit200Response.from_json(json)
# print the JSON string representation of the object
print(SetDiscordRoleLimit200Response.to_json())

# convert the object into a dict
set_discord_role_limit200_response_dict = set_discord_role_limit200_response_instance.to_dict()
# create an instance of SetDiscordRoleLimit200Response from a dict
set_discord_role_limit200_response_from_dict = SetDiscordRoleLimit200Response.from_dict(set_discord_role_limit200_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


