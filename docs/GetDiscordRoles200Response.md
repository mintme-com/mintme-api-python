# GetDiscordRoles200Response


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**connected** | **bool** |  | [optional] 
**connect_url** | **str** |  | [optional] 
**roles** | [**List[GetDiscordRoles200ResponseRolesInner]**](GetDiscordRoles200ResponseRolesInner.md) |  | [optional] 

## Example

```python
from mintme_api.models.get_discord_roles200_response import GetDiscordRoles200Response

# TODO update the JSON string below
json = "{}"
# create an instance of GetDiscordRoles200Response from a JSON string
get_discord_roles200_response_instance = GetDiscordRoles200Response.from_json(json)
# print the JSON string representation of the object
print(GetDiscordRoles200Response.to_json())

# convert the object into a dict
get_discord_roles200_response_dict = get_discord_roles200_response_instance.to_dict()
# create an instance of GetDiscordRoles200Response from a dict
get_discord_roles200_response_from_dict = GetDiscordRoles200Response.from_dict(get_discord_roles200_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


