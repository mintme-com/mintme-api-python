# CurrencyBondingCurvePool

Bonding curve tokens only. Market lists have only balance and locked.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**balance** | **str** |  | [optional] 
**locked** | **bool** |  | [optional] 
**subunit** | **int** |  | [optional] 
**token_name** | **str** |  | [optional] 
**token_avatar** | **str** |  | [optional] 
**token_url** | **str** |  | [optional] 
**owner_nickname** | **str** |  | [optional] 
**owner_avatar** | **str** |  | [optional] 
**owner_url** | **str** |  | [optional] 
**symbol** | **str** |  | [optional] 
**blockchain_symbol** | **str** |  | [optional] 

## Example

```python
from mintme_api.models.currency_bonding_curve_pool import CurrencyBondingCurvePool

# TODO update the JSON string below
json = "{}"
# create an instance of CurrencyBondingCurvePool from a JSON string
currency_bonding_curve_pool_instance = CurrencyBondingCurvePool.from_json(json)
# print the JSON string representation of the object
print(CurrencyBondingCurvePool.to_json())

# convert the object into a dict
currency_bonding_curve_pool_dict = currency_bonding_curve_pool_instance.to_dict()
# create an instance of CurrencyBondingCurvePool from a dict
currency_bonding_curve_pool_from_dict = CurrencyBondingCurvePool.from_dict(currency_bonding_curve_pool_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


