# MarketSummary


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**trading_pairs** | **str** |  | 
**type** | **str** |  | 
**last_price** | **str** |  | 
**base_currency** | **str** |  | 
**quote_currency** | **str** |  | 
**lowest_ask** | **str** |  | 
**highest_bid** | **str** |  | 
**base_volume** | **str** |  | 
**quote_volume** | **str** |  | 
**price_change_percent_24h** | **float** |  | 
**highest_price_24h** | **str** |  | 
**lowest_price_24h** | **str** |  | 

## Example

```python
from mintme_api.models.market_summary import MarketSummary

# TODO update the JSON string below
json = "{}"
# create an instance of MarketSummary from a JSON string
market_summary_instance = MarketSummary.from_json(json)
# print the JSON string representation of the object
print(MarketSummary.to_json())

# convert the object into a dict
market_summary_dict = market_summary_instance.to_dict()
# create an instance of MarketSummary from a dict
market_summary_from_dict = MarketSummary.from_dict(market_summary_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


