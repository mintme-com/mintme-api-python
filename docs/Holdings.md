# Holdings


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**token** | **str** | Token name | 
**min** | **str** | Amount from the request, null when it was not given | 
**holds** | **bool** |  | 
**complete** | **bool** | False when a connected wallet could not be read | 

## Example

```python
from mintme_api.models.holdings import Holdings

# TODO update the JSON string below
json = "{}"
# create an instance of Holdings from a JSON string
holdings_instance = Holdings.from_json(json)
# print the JSON string representation of the object
print(Holdings.to_json())

# convert the object into a dict
holdings_dict = holdings_instance.to_dict()
# create an instance of Holdings from a dict
holdings_from_dict = Holdings.from_dict(holdings_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


