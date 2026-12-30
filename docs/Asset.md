# Asset


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** |  | 
**type_of_token** | **str** | Main network of the token in lower case; tokens only | [optional] 
**can_withdraw** | **bool** | false while withdrawals are switched off | 
**can_deposit** | **bool** | false while deposits are switched off | 
**min_withdraw** | **str** |  | 
**max_withdraw** | **int** | Tokens only | [optional] 
**maker_fee** | **str** | 0.005 is 0.5% | 
**taker_fee** | **str** | 0.005 is 0.5% | 
**unified_cryptoasset_id** | **int** | CoinMarketCap id; only for coins listed there | [optional] 
**token_address** | **str** | Tokens only | [optional] 
**contract_address** | **str** | Tokens only | [optional] 

## Example

```python
from mintme_api.models.asset import Asset

# TODO update the JSON string below
json = "{}"
# create an instance of Asset from a JSON string
asset_instance = Asset.from_json(json)
# print the JSON string representation of the object
print(Asset.to_json())

# convert the object into a dict
asset_dict = asset_instance.to_dict()
# create an instance of Asset from a dict
asset_from_dict = Asset.from_dict(asset_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


