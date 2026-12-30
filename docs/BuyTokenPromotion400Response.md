# BuyTokenPromotion400Response


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**code** | **int** | Usually the HTTP status code. Not present in every answer. | [optional] 
**message** | **str** |  | [optional] 
**error** | **str** |  | [optional] 
**error_code** | **str** | Stable name of the error, for example INVALID_PARAMETER. Not present in every answer. | [optional] 
**parameter** | **str** | Name of the wrong or missing parameter, when there is one | [optional] 
**price** | **str** |  | [optional] 
**currency** | **str** |  | [optional] 

## Example

```python
from mintme_api.models.buy_token_promotion400_response import BuyTokenPromotion400Response

# TODO update the JSON string below
json = "{}"
# create an instance of BuyTokenPromotion400Response from a JSON string
buy_token_promotion400_response_instance = BuyTokenPromotion400Response.from_json(json)
# print the JSON string representation of the object
print(BuyTokenPromotion400Response.to_json())

# convert the object into a dict
buy_token_promotion400_response_dict = buy_token_promotion400_response_instance.to_dict()
# create an instance of BuyTokenPromotion400Response from a dict
buy_token_promotion400_response_from_dict = BuyTokenPromotion400Response.from_dict(buy_token_promotion400_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


