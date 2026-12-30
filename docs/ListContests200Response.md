# ListContests200Response


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**contests** | [**List[Contest]**](Contest.md) |  | [optional] 
**total** | **int** |  | [optional] 
**prize_fee** | **str** |  | [optional] 

## Example

```python
from mintme_api.models.list_contests200_response import ListContests200Response

# TODO update the JSON string below
json = "{}"
# create an instance of ListContests200Response from a JSON string
list_contests200_response_instance = ListContests200Response.from_json(json)
# print the JSON string representation of the object
print(ListContests200Response.to_json())

# convert the object into a dict
list_contests200_response_dict = list_contests200_response_instance.to_dict()
# create an instance of ListContests200Response from a dict
list_contests200_response_from_dict = ListContests200Response.from_dict(list_contests200_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


