# PayContestRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**places** | **Dict[str, int]** | Map entry IDs to unique places starting at 1. Use 0 for each participation prize. | 

## Example

```python
from mintme_api.models.pay_contest_request import PayContestRequest

# TODO update the JSON string below
json = "{}"
# create an instance of PayContestRequest from a JSON string
pay_contest_request_instance = PayContestRequest.from_json(json)
# print the JSON string representation of the object
print(PayContestRequest.to_json())

# convert the object into a dict
pay_contest_request_dict = pay_contest_request_instance.to_dict()
# create an instance of PayContestRequest from a dict
pay_contest_request_from_dict = PayContestRequest.from_dict(pay_contest_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


