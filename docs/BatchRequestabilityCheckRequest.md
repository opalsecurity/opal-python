# BatchRequestabilityCheckRequest

The user and assets to check.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**user_id** | **UUID** | The ID of the user the access would be for. | 
**requester_id** | **UUID** | Optional ID of the person filling in the form when different from user_id. Adds the on-behalf check evaluated as that requester, following EnforceRequestOnBehalfOfUser.  | [optional] 
**ids** | **List[UUID]** | The asset IDs to check. Duplicates are dropped. | 

## Example

```python
from opal_security.models.batch_requestability_check_request import BatchRequestabilityCheckRequest

# TODO update the JSON string below
json = "{}"
# create an instance of BatchRequestabilityCheckRequest from a JSON string
batch_requestability_check_request_instance = BatchRequestabilityCheckRequest.from_json(json)
# print the JSON string representation of the object
print(BatchRequestabilityCheckRequest.to_json())

# convert the object into a dict
batch_requestability_check_request_dict = batch_requestability_check_request_instance.to_dict()
# create an instance of BatchRequestabilityCheckRequest from a dict
batch_requestability_check_request_from_dict = BatchRequestabilityCheckRequest.from_dict(batch_requestability_check_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


