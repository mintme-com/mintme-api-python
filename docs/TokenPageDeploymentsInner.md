# TokenPageDeploymentsInner


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**blockchain** | **str** |  | [optional] 
**address** | **str** | Contract address on this blockchain | [optional] 

## Example

```python
from mintme_api.models.token_page_deployments_inner import TokenPageDeploymentsInner

# TODO update the JSON string below
json = "{}"
# create an instance of TokenPageDeploymentsInner from a JSON string
token_page_deployments_inner_instance = TokenPageDeploymentsInner.from_json(json)
# print the JSON string representation of the object
print(TokenPageDeploymentsInner.to_json())

# convert the object into a dict
token_page_deployments_inner_dict = token_page_deployments_inner_instance.to_dict()
# create an instance of TokenPageDeploymentsInner from a dict
token_page_deployments_inner_from_dict = TokenPageDeploymentsInner.from_dict(token_page_deployments_inner_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


