# BatchRequestabilityCheckResult

Whether one asset is requestable for the user, and why.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **UUID** | The ID of the asset that was checked. | 
**requestable** | **bool** |  | 
**reason** | [**RequestabilityReasonEnum**](RequestabilityReasonEnum.md) |  | 
**access_levels** | [**List[RequestableAccessLevel]**](RequestableAccessLevel.md) | Per-access-level requestability. Omitted when reason is NOT_FOUND. | [optional] 

## Example

```python
from opal_security.models.batch_requestability_check_result import BatchRequestabilityCheckResult

# TODO update the JSON string below
json = "{}"
# create an instance of BatchRequestabilityCheckResult from a JSON string
batch_requestability_check_result_instance = BatchRequestabilityCheckResult.from_json(json)
# print the JSON string representation of the object
print(BatchRequestabilityCheckResult.to_json())

# convert the object into a dict
batch_requestability_check_result_dict = batch_requestability_check_result_instance.to_dict()
# create an instance of BatchRequestabilityCheckResult from a dict
batch_requestability_check_result_from_dict = BatchRequestabilityCheckResult.from_dict(batch_requestability_check_result_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


