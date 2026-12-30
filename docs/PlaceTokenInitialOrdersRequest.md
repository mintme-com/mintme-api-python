# PlaceTokenInitialOrdersRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**market** | **str** |  | [optional] [default to 'MINTME']
**init_token_price** | **str** | Starting price in the market currency, using that market&#39;s precision | 
**price_growth** | **int** | Percentage increase each time the offer number doubles, before rounding. Starting at 1 with 50% growth, offers 1, 2 and 4 cost 1, 1.50 and 2.25 per token. Each offer costs at least one market price increment more than the previous one. | 
**tokens_for_sale** | **int** |  | 

## Example

```python
from mintme_api.models.place_token_initial_orders_request import PlaceTokenInitialOrdersRequest

# TODO update the JSON string below
json = "{}"
# create an instance of PlaceTokenInitialOrdersRequest from a JSON string
place_token_initial_orders_request_instance = PlaceTokenInitialOrdersRequest.from_json(json)
# print the JSON string representation of the object
print(PlaceTokenInitialOrdersRequest.to_json())

# convert the object into a dict
place_token_initial_orders_request_dict = place_token_initial_orders_request_instance.to_dict()
# create an instance of PlaceTokenInitialOrdersRequest from a dict
place_token_initial_orders_request_from_dict = PlaceTokenInitialOrdersRequest.from_dict(place_token_initial_orders_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


