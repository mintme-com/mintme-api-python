# OrderRequest

All fields are required. Send an empty string for a price or amount that does not apply. The price of a market order may be empty or \"0\".

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**base** | **str** | Base name | 
**quote** | **str** | Quote name | 
**action** | **str** | buy or sell for coin and token markets, donation for token markets only, except bonding curve tokens | 
**amount_input** | **str** | Amount to buy or sell in base, up to 99999999.9999; when buying a bonding curve token, the amount to spend in quote. Empty for a donation. An amount with more decimal places than amount_precision of the market (see /dev/api/v2/open/markets/) is refused with errorCode INVALID_PARAMETER. | 
**price_input** | **str** | Price in quote, up to 99999999.9999. Empty or \&quot;0\&quot; when marketPrice is true, empty for a donation. Bonding curve tokens do not take a price. | 
**donation_amount** | **str** | Amount to donate in quote. Empty for buy and sell. | 
**market_price** | **bool** | Trade at the market price. We request cancellation of any unfilled part immediately, but it can still trade until cancellation is confirmed. Check status and filledAmount before placing a replacement order. Always true for a bonding curve token, whose curve sets the price. | 

## Example

```python
from mintme_api.models.order_request import OrderRequest

# TODO update the JSON string below
json = "{}"
# create an instance of OrderRequest from a JSON string
order_request_instance = OrderRequest.from_json(json)
# print the JSON string representation of the object
print(OrderRequest.to_json())

# convert the object into a dict
order_request_dict = order_request_instance.to_dict()
# create an instance of OrderRequest from a dict
order_request_from_dict = OrderRequest.from_dict(order_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


