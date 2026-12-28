# UserRequestabilityCheck

Whether an asset is requestable for a user, and why.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**resource_id** | **UUID** | The ID of the resource that was checked. Set for resource checks. | [optional] 
**group_id** | **UUID** | The ID of the group that was checked. Set for group checks. | [optional] 
**app_id** | **UUID** | The ID of the app that was checked. Set for app checks. | [optional] 
**user_id** | **UUID** | The ID of the user that was checked. | 
**requestable** | **bool** |  | 
**reason** | [**RequestabilityReasonEnum**](RequestabilityReasonEnum.md) |  | 
**access_levels** | [**List[RequestableAccessLevel]**](RequestableAccessLevel.md) | Per-access-level requestability. Omitted for apps; empty remote ID for assets without levels. | [optional] 

## Example

```python
from opal_security.models.user_requestability_check import UserRequestabilityCheck

# TODO update the JSON string below
json = "{}"
# create an instance of UserRequestabilityCheck from a JSON string
user_requestability_check_instance = UserRequestabilityCheck.from_json(json)
# print the JSON string representation of the object
print(UserRequestabilityCheck.to_json())

# convert the object into a dict
user_requestability_check_dict = user_requestability_check_instance.to_dict()
# create an instance of UserRequestabilityCheck from a dict
user_requestability_check_from_dict = UserRequestabilityCheck.from_dict(user_requestability_check_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


