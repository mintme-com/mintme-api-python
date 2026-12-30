# UserOrder


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | **str** |  | 
**status** | **str** |  | 
**amount** | **str** |  | 
**filled_amount** | **str** | Amount bought or sold so far | 
**remaining_amount** | **str** | Amount not bought or sold | 
**average_price** | **str** | Average price of the filled amount, null when nothing is filled | [optional] 
**id** | **int** |  | [optional] 
**timestamp** | **int** | Last change or trade time in Unix seconds | [optional] 
**created_timestamp** | **int** | Creation time in Unix seconds, for orders only, not for trades | [optional] 
**side** | **int** | 1 - sell, 2 - buy, 3 - donation | 
**fee** | **str** |  | [optional] 
**market** | [**Market**](Market.md) |  | 
**fee_currency** | **str** | Symbol of the coin or token the fee was taken in | 
**price** | **str** |  | 

## Example

```python
from mintme_api.models.user_order import UserOrder

# TODO update the JSON string below
json = "{}"
# create an instance of UserOrder from a JSON string
user_order_instance = UserOrder.from_json(json)
# print the JSON string representation of the object
print(UserOrder.to_json())

# convert the object into a dict
user_order_dict = user_order_instance.to_dict()
# create an instance of UserOrder from a dict
user_order_from_dict = UserOrder.from_dict(user_order_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


