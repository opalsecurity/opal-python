# DeleteResourceUserRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**acting_user_id** | **UUID** | Record this Opal user as the actor of the access removal in the audit event instead of the caller. Only for service users an admin has allowed to act for users, in organizations with the feature enabled. The named user must be a person (not a service user) in the caller&#39;s organization and active in the identity provider. Authorization is unchanged: the caller still needs permission to edit assignments on the resource. The named user&#39;s own permissions on the resource are not evaluated. Unknown body fields are rejected, so a misspelled field fails instead of removing access as the caller. | [optional] 

## Example

```python
from opal_security.models.delete_resource_user_request import DeleteResourceUserRequest

# TODO update the JSON string below
json = "{}"
# create an instance of DeleteResourceUserRequest from a JSON string
delete_resource_user_request_instance = DeleteResourceUserRequest.from_json(json)
# print the JSON string representation of the object
print(DeleteResourceUserRequest.to_json())

# convert the object into a dict
delete_resource_user_request_dict = delete_resource_user_request_instance.to_dict()
# create an instance of DeleteResourceUserRequest from a dict
delete_resource_user_request_from_dict = DeleteResourceUserRequest.from_dict(delete_resource_user_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


