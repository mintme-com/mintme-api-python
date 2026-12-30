# GetTokenDeployment200ResponseBlockchainsInner


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**blockchain** | **str** |  | [optional] 
**currency** | **str** |  | [optional] 
**price** | **str** |  | [optional] 
**free** | **bool** |  | [optional] 
**free_by_mining** | **bool** | Launch for free by mining instead of paying the price. See GET deployment/mining and use payment&#x3D;mining. | [optional] 
**liquidity_market** | **str** | Null if the network does not support Liquidity Tokens or the token is not eligible, for example because of open sell offers, a pending bounty or a required purchase on the website | [optional] 

## Example

```python
from mintme_api.models.get_token_deployment200_response_blockchains_inner import GetTokenDeployment200ResponseBlockchainsInner

# TODO update the JSON string below
json = "{}"
# create an instance of GetTokenDeployment200ResponseBlockchainsInner from a JSON string
get_token_deployment200_response_blockchains_inner_instance = GetTokenDeployment200ResponseBlockchainsInner.from_json(json)
# print the JSON string representation of the object
print(GetTokenDeployment200ResponseBlockchainsInner.to_json())

# convert the object into a dict
get_token_deployment200_response_blockchains_inner_dict = get_token_deployment200_response_blockchains_inner_instance.to_dict()
# create an instance of GetTokenDeployment200ResponseBlockchainsInner from a dict
get_token_deployment200_response_blockchains_inner_from_dict = GetTokenDeployment200ResponseBlockchainsInner.from_dict(get_token_deployment200_response_blockchains_inner_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


