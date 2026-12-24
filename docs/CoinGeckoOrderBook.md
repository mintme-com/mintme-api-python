# CoinGeckoOrderBook


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ticker_id** | **str** |  | 
**timestamp** | **int** |  | 
**bids** | **List[List[str]]** |  | 
**asks** | **List[List[str]]** |  | 

## Example

```python
from mintme_api.models.coin_gecko_order_book import CoinGeckoOrderBook

# TODO update the JSON string below
json = "{}"
# create an instance of CoinGeckoOrderBook from a JSON string
coin_gecko_order_book_instance = CoinGeckoOrderBook.from_json(json)
# print the JSON string representation of the object
print(CoinGeckoOrderBook.to_json())

# convert the object into a dict
coin_gecko_order_book_dict = coin_gecko_order_book_instance.to_dict()
# create an instance of CoinGeckoOrderBook from a dict
coin_gecko_order_book_from_dict = CoinGeckoOrderBook.from_dict(coin_gecko_order_book_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


