# ShopProduct


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**title** | **str** |  | [optional] 
**description** | **str** |  | [optional] 
**price** | **str** | Price in tokens from 0.0001 to 100000 | [optional] 
**quantity** | **int** | Total quantity. Zero means unlimited. | [optional] 
**id** | **int** |  | [optional] 
**token** | **str** |  | [optional] 
**created_at** | **int** | Unix time in seconds | [optional] 
**url** | **str** | Where buyers can order on the website | [optional] 

## Example

```python
from mintme_api.models.shop_product import ShopProduct

# TODO update the JSON string below
json = "{}"
# create an instance of ShopProduct from a JSON string
shop_product_instance = ShopProduct.from_json(json)
# print the JSON string representation of the object
print(ShopProduct.to_json())

# convert the object into a dict
shop_product_dict = shop_product_instance.to_dict()
# create an instance of ShopProduct from a dict
shop_product_from_dict = ShopProduct.from_dict(shop_product_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


