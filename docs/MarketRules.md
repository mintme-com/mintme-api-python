# MarketRules


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**market** | **str** | Market name, BASE_QUOTE | 
**base** | **str** | Base currency | 
**quote** | **str** | Quote currency, the currency of the price | 
**type** | **str** |  | 
**trading** | **bool** | Whether the market accepts new orders now | 
**price_precision** | **int** | Maximum decimal places of the price; the lowest price is one unit of the last place. null on bonding_curve markets | 
**amount_precision** | **int** | Maximum decimal places of the amount | 
**min_amount** | **str** | Minimum amount | 
**min_order_value** | **str** | Minimum price x amount, in min_order_value_currency. null: no minimum | 
**min_order_value_usd** | **str** | US dollar value that min_order_value follows. null: no US dollar minimum now | 
**order_types** | **List[str]** | limit: send the price in priceInput. market: send marketPrice&#x3D;true, with priceInput empty or 0 | 
**maker_fee** | **str** | Standard fee rate, 0.005 is 0.5%. An account may have its own rate. null on bonding_curve markets, which have no makers | 
**taker_fee** | **str** | On bonding_curve markets this is the maximum fee rate: the higher of the buy and sell rates. On order_book markets this is the standard rate and an account may have its own rate. 0.005 is 0.5% | 
**websocket_market** | **str** | Name of this market on wss://api.mintme.com. null on bonding_curve markets, which are not there | 
**min_order_value_currency** | **str** | Currency of min_order_value | 

## Example

```python
from mintme_api.models.market_rules import MarketRules

# TODO update the JSON string below
json = "{}"
# create an instance of MarketRules from a JSON string
market_rules_instance = MarketRules.from_json(json)
# print the JSON string representation of the object
print(MarketRules.to_json())

# convert the object into a dict
market_rules_dict = market_rules_instance.to_dict()
# create an instance of MarketRules from a dict
market_rules_from_dict = MarketRules.from_dict(market_rules_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


