# TokenPageUpdate

All minimums are amounts of this token from 0 to 999999.9999 with at most four decimal places.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**description** | **str** |  | [optional] 
**twitter_url** | **str** | X or Twitter profile | [optional] 
**facebook_url** | **str** |  | [optional] 
**telegram_url** | **str** |  | [optional] 
**discord_url** | **str** |  | [optional] 
**tiktok_url** | **str** |  | [optional] 
**instagram_url** | **str** |  | [optional] 
**reddit_url** | **str** |  | [optional] 
**github_url** | **str** |  | [optional] 
**youtube_channel_id** | **str** | YouTube channel ID, not a URL | [optional] 
**token_proposal_min_amount** | **str** | Minimum to create a proposal or vote on one | [optional] 
**dm_min_amount** | **str** | Minimum to send you a direct message. Meeting the minimum for any one of your tokens is enough. Zero lets everyone message you. | [optional] 
**comment_min_amount** | **str** | Minimum to comment | [optional] 

## Example

```python
from mintme_api.models.token_page_update import TokenPageUpdate

# TODO update the JSON string below
json = "{}"
# create an instance of TokenPageUpdate from a JSON string
token_page_update_instance = TokenPageUpdate.from_json(json)
# print the JSON string representation of the object
print(TokenPageUpdate.to_json())

# convert the object into a dict
token_page_update_dict = token_page_update_instance.to_dict()
# create an instance of TokenPageUpdate from a dict
token_page_update_from_dict = TokenPageUpdate.from_dict(token_page_update_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


