# GetDiscordRoles200ResponseRolesInner


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**role_id** | **str** |  | [optional] 
**name** | **str** |  | [optional] 
**manageable** | **bool** |  | [optional] 
**required_balance** | **str** | Minimum tokens, or null if no limit is set | [optional] 

## Example

```python
from mintme_api.models.get_discord_roles200_response_roles_inner import GetDiscordRoles200ResponseRolesInner

# TODO update the JSON string below
json = "{}"
# create an instance of GetDiscordRoles200ResponseRolesInner from a JSON string
get_discord_roles200_response_roles_inner_instance = GetDiscordRoles200ResponseRolesInner.from_json(json)
# print the JSON string representation of the object
print(GetDiscordRoles200ResponseRolesInner.to_json())

# convert the object into a dict
get_discord_roles200_response_roles_inner_dict = get_discord_roles200_response_roles_inner_instance.to_dict()
# create an instance of GetDiscordRoles200ResponseRolesInner from a dict
get_discord_roles200_response_roles_inner_from_dict = GetDiscordRoles200ResponseRolesInner.from_dict(get_discord_roles200_response_roles_inner_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


