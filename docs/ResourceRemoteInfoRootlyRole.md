# ResourceRemoteInfoRootlyRole

Remote info for a Rootly incident response role.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**role_id** | **str** | The id of the Rootly incident response role. | 

## Example

```python
from opal_security.models.resource_remote_info_rootly_role import ResourceRemoteInfoRootlyRole

# TODO update the JSON string below
json = "{}"
# create an instance of ResourceRemoteInfoRootlyRole from a JSON string
resource_remote_info_rootly_role_instance = ResourceRemoteInfoRootlyRole.from_json(json)
# print the JSON string representation of the object
print(ResourceRemoteInfoRootlyRole.to_json())

# convert the object into a dict
resource_remote_info_rootly_role_dict = resource_remote_info_rootly_role_instance.to_dict()
# create an instance of ResourceRemoteInfoRootlyRole from a dict
resource_remote_info_rootly_role_from_dict = ResourceRemoteInfoRootlyRole.from_dict(resource_remote_info_rootly_role_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


