# CreatedToken


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** | Token name as saved | 
**url** | **str** | Address of the token page | 
**market** | **str** | Default market name, BASE_QUOTE. You can choose a different market at launch. | 
**base** | **str** | Base currency | 
**quote** | **str** | Quote currency, the currency of the price | 
**deployed** | **bool** | Whether the token is on a blockchain | 

## Example

```python
from mintme_api.models.created_token import CreatedToken

# TODO update the JSON string below
json = "{}"
# create an instance of CreatedToken from a JSON string
created_token_instance = CreatedToken.from_json(json)
# print the JSON string representation of the object
print(CreatedToken.to_json())

# convert the object into a dict
created_token_dict = created_token_instance.to_dict()
# create an instance of CreatedToken from a dict
created_token_from_dict = CreatedToken.from_dict(created_token_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


