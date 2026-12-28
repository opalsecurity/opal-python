# UserVisibilityCheck

Whether an entity is visible to a user, and why.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**visible** | **bool** |  | 
**reason** | [**VisibilityReasonEnum**](VisibilityReasonEnum.md) |  | 

## Example

```python
from opal_security.models.user_visibility_check import UserVisibilityCheck

# TODO update the JSON string below
json = "{}"
# create an instance of UserVisibilityCheck from a JSON string
user_visibility_check_instance = UserVisibilityCheck.from_json(json)
# print the JSON string representation of the object
print(UserVisibilityCheck.to_json())

# convert the object into a dict
user_visibility_check_dict = user_visibility_check_instance.to_dict()
# create an instance of UserVisibilityCheck from a dict
user_visibility_check_from_dict = UserVisibilityCheck.from_dict(user_visibility_check_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


