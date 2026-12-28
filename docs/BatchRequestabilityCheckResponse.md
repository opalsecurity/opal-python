# BatchRequestabilityCheckResponse

Requestability of each asset, in request order.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**user_id** | **UUID** | The ID of the user that was checked. | 
**results** | [**List[BatchRequestabilityCheckResult]**](BatchRequestabilityCheckResult.md) |  | 

## Example

```python
from opal_security.models.batch_requestability_check_response import BatchRequestabilityCheckResponse

# TODO update the JSON string below
json = "{}"
# create an instance of BatchRequestabilityCheckResponse from a JSON string
batch_requestability_check_response_instance = BatchRequestabilityCheckResponse.from_json(json)
# print the JSON string representation of the object
print(BatchRequestabilityCheckResponse.to_json())

# convert the object into a dict
batch_requestability_check_response_dict = batch_requestability_check_response_instance.to_dict()
# create an instance of BatchRequestabilityCheckResponse from a dict
batch_requestability_check_response_from_dict = BatchRequestabilityCheckResponse.from_dict(batch_requestability_check_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


