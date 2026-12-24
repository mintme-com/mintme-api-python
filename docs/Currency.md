# Currency

A coin or a token. Coins have only id, name, symbol, assetMoneySymbol and blockchainMoneySymbol.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | **str** |  | [optional] 
**deployment_status** | **str** |  | [optional] 
**networks** | **List[str]** | Networks the token is deployed on; not present in market lists | [optional] 
**price_decimals** | **int** |  | [optional] 
**has_tax** | **bool** |  | [optional] 
**is_pausable** | **bool** |  | [optional] 
**deposits_disabled** | **bool** |  | [optional] 
**withdrawals_disabled** | **bool** |  | [optional] 
**trades_disabled** | **bool** |  | [optional] 
**blocked** | **bool** |  | [optional] 
**quiet** | **bool** |  | [optional] 
**available_content_reward** | **bool** |  | [optional] 
**bonding_curve_type** | **bool** |  | [optional] 
**bonding_curve_pool** | [**CurrencyBondingCurvePool**](CurrencyBondingCurvePool.md) |  | [optional] 
**id** | **int** |  | 
**name** | **str** |  | 
**symbol** | **str** |  | 
**asset_money_symbol** | **str** |  | 
**blockchain_money_symbol** | **str** |  | 

## Example

```python
from mintme_api.models.currency import Currency

# TODO update the JSON string below
json = "{}"
# create an instance of Currency from a JSON string
currency_instance = Currency.from_json(json)
# print the JSON string representation of the object
print(Currency.to_json())

# convert the object into a dict
currency_dict = currency_instance.to_dict()
# create an instance of Currency from a dict
currency_from_dict = Currency.from_dict(currency_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


