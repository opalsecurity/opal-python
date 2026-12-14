# RequestReviewer

A reviewer in a request stage

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **UUID** | The unique identifier of the reviewer | 
**full_name** | **str** | The user&#39;s full name. | [optional] 
**status** | **str** | The status of this reviewer&#39;s review | 
**decided_via_user_id** | **UUID** | The service user that sent this reviewer&#39;s decision through an integration, using &#x60;acting_user_id&#x60;. Unset when the reviewer decided directly. | [optional] 

## Example

```python
from opal_security.models.request_reviewer import RequestReviewer

# TODO update the JSON string below
json = "{}"
# create an instance of RequestReviewer from a JSON string
request_reviewer_instance = RequestReviewer.from_json(json)
# print the JSON string representation of the object
print(RequestReviewer.to_json())

# convert the object into a dict
request_reviewer_dict = request_reviewer_instance.to_dict()
# create an instance of RequestReviewer from a dict
request_reviewer_from_dict = RequestReviewer.from_dict(request_reviewer_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


