# MarketStatusDetails


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**last** | **str** |  | 
**volume** | **str** |  | 
**open** | **str** |  | 
**close** | **str** |  | 
**high** | **str** |  | 
**low** | **str** |  | 
**deal** | **str** |  | 
**quote** | **str** |  | 
**base** | **str** |  | 
**buy_depth** | **str** |  | 
**liquidity** | **str** | Bonding curve token markets only | [optional] 

## Example

```python
from mintme_api.models.market_status_details import MarketStatusDetails

# TODO update the JSON string below
json = "{}"
# create an instance of MarketStatusDetails from a JSON string
market_status_details_instance = MarketStatusDetails.from_json(json)
# print the JSON string representation of the object
print(MarketStatusDetails.to_json())

# convert the object into a dict
market_status_details_dict = market_status_details_instance.to_dict()
# create an instance of MarketStatusDetails from a dict
market_status_details_from_dict = MarketStatusDetails.from_dict(market_status_details_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


