# UserDeal


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**deal_order_id** | **int** | The other party&#39;s exchange order ID. For bonding-curve and wallet trades, the same value as orderId. | [optional] 
**order_id** | **int** | The user&#39;s exchange order ID. Otherwise the bonding-curve trade ID or wallet transaction ID (zero for wallet donations). | [optional] 
**is_donation** | **bool** |  | 
**id** | **int** |  | [optional] 
**timestamp** | **int** | Last change or trade time in Unix seconds | [optional] 
**created_timestamp** | **int** | Creation time in Unix seconds, for orders only, not for trades | [optional] 
**side** | **int** | 1 - sell, 2 - buy, 3 - donation | 
**fee** | **str** |  | [optional] 
**market** | [**Market**](Market.md) |  | 
**amount** | **str** |  | 
**price** | **str** |  | 

## Example

```python
from mintme_api.models.user_deal import UserDeal

# TODO update the JSON string below
json = "{}"
# create an instance of UserDeal from a JSON string
user_deal_instance = UserDeal.from_json(json)
# print the JSON string representation of the object
print(UserDeal.to_json())

# convert the object into a dict
user_deal_dict = user_deal_instance.to_dict()
# create an instance of UserDeal from a dict
user_deal_from_dict = UserDeal.from_dict(user_deal_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


