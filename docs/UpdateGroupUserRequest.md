# UpdateGroupUserRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**duration_minutes** | **int** | The updated duration for which the group can be accessed (in minutes). Use 0 for indefinite, or a negative value to revoke access. | 
**access_level_remote_id** | **str** | The updated remote ID of the access level granted to this user. | [optional] 
**acting_user_id** | **UUID** | Record this Opal user as the actor of the membership change in the audit event instead of the caller. Only for service users an admin has allowed to act for users, in organizations with the feature enabled. The named user must be a person (not a service user) in the caller&#39;s organization and active in the identity provider. Authorization is unchanged: the caller still needs permission to edit assignments on the group. The named user&#39;s own permissions on the group are not evaluated. | [optional] 

## Example

```python
from opal_security.models.update_group_user_request import UpdateGroupUserRequest

# TODO update the JSON string below
json = "{}"
# create an instance of UpdateGroupUserRequest from a JSON string
update_group_user_request_instance = UpdateGroupUserRequest.from_json(json)
# print the JSON string representation of the object
print(UpdateGroupUserRequest.to_json())

# convert the object into a dict
update_group_user_request_dict = update_group_user_request_instance.to_dict()
# create an instance of UpdateGroupUserRequest from a dict
update_group_user_request_from_dict = UpdateGroupUserRequest.from_dict(update_group_user_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


