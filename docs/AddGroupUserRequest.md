# AddGroupUserRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**duration_minutes** | **int** | The duration for which the group can be accessed (in minutes). Use 0 to set to indefinite. | 
**access_level_remote_id** | **str** | The remote ID of the access level to grant to this user. If omitted, the default access level remote ID value (empty string) is used. | [optional] 
**acting_user_id** | **UUID** | Record this Opal user as the actor of the membership add in the audit event instead of the caller. Only for service users an admin has allowed to act for users, in organizations with the feature enabled. The named user must be a person (not a service user) in the caller&#39;s organization and active in the identity provider. Authorization is unchanged: the caller still needs permission to edit assignments on the group. The named user&#39;s own permissions on the group are not evaluated. | [optional] 

## Example

```python
from opal_security.models.add_group_user_request import AddGroupUserRequest

# TODO update the JSON string below
json = "{}"
# create an instance of AddGroupUserRequest from a JSON string
add_group_user_request_instance = AddGroupUserRequest.from_json(json)
# print the JSON string representation of the object
print(AddGroupUserRequest.to_json())

# convert the object into a dict
add_group_user_request_dict = add_group_user_request_instance.to_dict()
# create an instance of AddGroupUserRequest from a dict
add_group_user_request_from_dict = AddGroupUserRequest.from_dict(add_group_user_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


