# PublicTokenAllOfMarkets


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**market** | **str** | BASE_QUOTE as in the ticker | [optional] 
**last_price** | **str** | Last trade price in the quote currency | [optional] 
**base_volume** | **str** | Tokens traded in the last 24 hours | [optional] 
**quote_volume** | **str** | Value traded in the quote currency in the last 24 hours | [optional] 

## Example

```python
from mintme_api.models.public_token_all_of_markets import PublicTokenAllOfMarkets

# TODO update the JSON string below
json = "{}"
# create an instance of PublicTokenAllOfMarkets from a JSON string
public_token_all_of_markets_instance = PublicTokenAllOfMarkets.from_json(json)
# print the JSON string representation of the object
print(PublicTokenAllOfMarkets.to_json())

# convert the object into a dict
public_token_all_of_markets_dict = public_token_all_of_markets_instance.to_dict()
# create an instance of PublicTokenAllOfMarkets from a dict
public_token_all_of_markets_from_dict = PublicTokenAllOfMarkets.from_dict(public_token_all_of_markets_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


