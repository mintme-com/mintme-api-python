# ShopFields


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**title** | **str** |  | [optional] 
**description** | **str** |  | [optional] 
**price** | **str** | Price in tokens from 0.0001 to 100000 | [optional] 
**quantity** | **int** | Total quantity. Zero means unlimited. | [optional] 

## Example

```python
from mintme_api.models.shop_fields import ShopFields

# TODO update the JSON string below
json = "{}"
# create an instance of ShopFields from a JSON string
shop_fields_instance = ShopFields.from_json(json)
# print the JSON string representation of the object
print(ShopFields.to_json())

# convert the object into a dict
shop_fields_dict = shop_fields_instance.to_dict()
# create an instance of ShopFields from a dict
shop_fields_from_dict = ShopFields.from_dict(shop_fields_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


