# ResourceRemoteInfoRootlyOnCallRole

Remote info for a Rootly on-call role.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**role_id** | **str** | The id of the Rootly on-call role. | 

## Example

```python
from opal_security.models.resource_remote_info_rootly_on_call_role import ResourceRemoteInfoRootlyOnCallRole

# TODO update the JSON string below
json = "{}"
# create an instance of ResourceRemoteInfoRootlyOnCallRole from a JSON string
resource_remote_info_rootly_on_call_role_instance = ResourceRemoteInfoRootlyOnCallRole.from_json(json)
# print the JSON string representation of the object
print(ResourceRemoteInfoRootlyOnCallRole.to_json())

# convert the object into a dict
resource_remote_info_rootly_on_call_role_dict = resource_remote_info_rootly_on_call_role_instance.to_dict()
# create an instance of ResourceRemoteInfoRootlyOnCallRole from a dict
resource_remote_info_rootly_on_call_role_from_dict = ResourceRemoteInfoRootlyOnCallRole.from_dict(resource_remote_info_rootly_on_call_role_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


