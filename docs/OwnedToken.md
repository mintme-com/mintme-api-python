# OwnedToken


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** |  | [optional] 
**url** | **str** |  | [optional] 
**website_url** | **str** |  | [optional] 
**logo_url** | **str** | Token logo | [optional] 
**cover_url** | **str** | Token cover image | [optional] 
**created_at** | **int** | Creation time in Unix seconds | [optional] 
**deployed** | **bool** | Whether the token is on a blockchain | [optional] 
**deployments** | [**List[TokenPageDeploymentsInner]**](TokenPageDeploymentsInner.md) | Completed deployments only | [optional] 
**description** | **str** |  | [optional] 
**twitter_url** | **str** |  | [optional] 
**facebook_url** | **str** |  | [optional] 
**telegram_url** | **str** |  | [optional] 
**discord_url** | **str** |  | [optional] 
**tiktok_url** | **str** |  | [optional] 
**instagram_url** | **str** |  | [optional] 
**reddit_url** | **str** |  | [optional] 
**github_url** | **str** |  | [optional] 
**youtube_channel_id** | **str** |  | [optional] 
**token_proposal_min_amount** | **str** | Minimum to create a proposal or vote on one | [optional] 
**dm_min_amount** | **str** | Minimum to send you a direct message. Meeting the minimum for any one of your tokens is enough. Zero lets everyone message you. | [optional] 
**comment_min_amount** | **str** | Minimum to comment | [optional] 

## Example

```python
from mintme_api.models.owned_token import OwnedToken

# TODO update the JSON string below
json = "{}"
# create an instance of OwnedToken from a JSON string
owned_token_instance = OwnedToken.from_json(json)
# print the JSON string representation of the object
print(OwnedToken.to_json())

# convert the object into a dict
owned_token_dict = owned_token_instance.to_dict()
# create an instance of OwnedToken from a dict
owned_token_from_dict = OwnedToken.from_dict(owned_token_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


