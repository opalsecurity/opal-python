# RequestableAccessLevel

Requestability of a single access level.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**access_level_remote_id** | **str** | The remote ID of the access level. Empty for assets without access levels. | 
**access_level_name** | **str** | The human-readable name of the access level. | [optional] 
**requestable** | **bool** |  | 
**reason** | [**RequestabilityReasonEnum**](RequestabilityReasonEnum.md) | Present when the access level is not requestable. | [optional] 
**max_duration_minutes** | **int** | The longest duration (in minutes) the user can request at this access level, from the request configuration that applies to them and capped at any organization-wide maximum. Present when the access level is requestable and has a limit; omitted when access can be requested indefinitely.  | [optional] 
**recommended_duration_minutes** | **int** | The duration (in minutes) Opal recommends the user request at this access level, from the request configuration that applies to them and capped at max_duration_minutes. -1 represents an indefinite duration. Present when the access level is requestable and a recommendation is set.  | [optional] 

## Example

```python
from opal_security.models.requestable_access_level import RequestableAccessLevel

# TODO update the JSON string below
json = "{}"
# create an instance of RequestableAccessLevel from a JSON string
requestable_access_level_instance = RequestableAccessLevel.from_json(json)
# print the JSON string representation of the object
print(RequestableAccessLevel.to_json())

# convert the object into a dict
requestable_access_level_dict = requestable_access_level_instance.to_dict()
# create an instance of RequestableAccessLevel from a dict
requestable_access_level_from_dict = RequestableAccessLevel.from_dict(requestable_access_level_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


