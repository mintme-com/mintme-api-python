# ShopOrder


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **int** |  | [optional] 
**buyer** | **str** | Nickname of the buyer | [optional] 
**note** | **str** |  | [optional] 
**price** | **str** | Price paid in tokens, including any bonus | [optional] 
**created_at** | **int** | Unix time in seconds | [optional] 
**status** | **str** | completed means paid and waiting for delivery. Other states are delivered, refunded and refund_pending (needs review). | [optional] 

## Example

```python
from mintme_api.models.shop_order import ShopOrder

# TODO update the JSON string below
json = "{}"
# create an instance of ShopOrder from a JSON string
shop_order_instance = ShopOrder.from_json(json)
# print the JSON string representation of the object
print(ShopOrder.to_json())

# convert the object into a dict
shop_order_dict = shop_order_instance.to_dict()
# create an instance of ShopOrder from a dict
shop_order_from_dict = ShopOrder.from_dict(shop_order_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


