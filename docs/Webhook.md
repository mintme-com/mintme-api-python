# Webhook


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **int** |  | 
**token** | **str** |  | 
**url** | **str** |  | 
**events** | **List[str]** |  | 
**active** | **bool** |  | 
**consecutive_failures** | **int** | Failed attempts since the last successful one | 
**created_at** | **datetime** |  | 
**disabled_at** | **datetime** |  | 

## Example

```python
from mintme_api.models.webhook import Webhook

# TODO update the JSON string below
json = "{}"
# create an instance of Webhook from a JSON string
webhook_instance = Webhook.from_json(json)
# print the JSON string representation of the object
print(Webhook.to_json())

# convert the object into a dict
webhook_dict = webhook_instance.to_dict()
# create an instance of Webhook from a dict
webhook_from_dict = Webhook.from_dict(webhook_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


