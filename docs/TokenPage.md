# TokenPage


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

## Example

```python
from mintme_api.models.token_page import TokenPage

# TODO update the JSON string below
json = "{}"
# create an instance of TokenPage from a JSON string
token_page_instance = TokenPage.from_json(json)
# print the JSON string representation of the object
print(TokenPage.to_json())

# convert the object into a dict
token_page_dict = token_page_instance.to_dict()
# create an instance of TokenPage from a dict
token_page_from_dict = TokenPage.from_dict(token_page_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


