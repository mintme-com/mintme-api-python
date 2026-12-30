# BuyTokenPromotionRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**tariff** | **str** | Exact duration from the price list | 
**currency** | **str** | Coin symbol from the price list | 

## Example

```python
from mintme_api.models.buy_token_promotion_request import BuyTokenPromotionRequest

# TODO update the JSON string below
json = "{}"
# create an instance of BuyTokenPromotionRequest from a JSON string
buy_token_promotion_request_instance = BuyTokenPromotionRequest.from_json(json)
# print the JSON string representation of the object
print(BuyTokenPromotionRequest.to_json())

# convert the object into a dict
buy_token_promotion_request_dict = buy_token_promotion_request_instance.to_dict()
# create an instance of BuyTokenPromotionRequest from a dict
buy_token_promotion_request_from_dict = BuyTokenPromotionRequest.from_dict(buy_token_promotion_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


