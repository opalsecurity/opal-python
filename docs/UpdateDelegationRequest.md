# UpdateDelegationRequest

Request body for updating the start and end times of a delegation. Omitted fields keep their current value. The resulting end time must be after the start time and in the future. 

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**start_time** | **datetime** | The new start time of the delegation. | [optional] 
**end_time** | **datetime** | The new end time of the delegation. Must be in the future. | [optional] 

## Example

```python
from opal_security.models.update_delegation_request import UpdateDelegationRequest

# TODO update the JSON string below
json = "{}"
# create an instance of UpdateDelegationRequest from a JSON string
update_delegation_request_instance = UpdateDelegationRequest.from_json(json)
# print the JSON string representation of the object
print(UpdateDelegationRequest.to_json())

# convert the object into a dict
update_delegation_request_dict = update_delegation_request_instance.to_dict()
# create an instance of UpdateDelegationRequest from a dict
update_delegation_request_from_dict = UpdateDelegationRequest.from_dict(update_delegation_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


