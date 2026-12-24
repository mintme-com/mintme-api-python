# Ticker


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**base_id** | **int** |  | [optional] 
**quote_id** | **int** |  | [optional] 
**last_price** | **str** |  | 
**base_volume** | **str** |  | 
**quote_volume** | **str** |  | 
**is_frozen** | **int** | 1 when trading is stopped | 

## Example

```python
from mintme_api.models.ticker import Ticker

# TODO update the JSON string below
json = "{}"
# create an instance of Ticker from a JSON string
ticker_instance = Ticker.from_json(json)
# print the JSON string representation of the object
print(Ticker.to_json())

# convert the object into a dict
ticker_dict = ticker_instance.to_dict()
# create an instance of Ticker from a dict
ticker_from_dict = Ticker.from_dict(ticker_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


