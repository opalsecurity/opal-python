# ResourceRemoteInfoTailscaleRole

Remote info for Tailscale user role.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**role_name** | **str** | The name of the Tailscale user role. | 

## Example

```python
from opal_security.models.resource_remote_info_tailscale_role import ResourceRemoteInfoTailscaleRole

# TODO update the JSON string below
json = "{}"
# create an instance of ResourceRemoteInfoTailscaleRole from a JSON string
resource_remote_info_tailscale_role_instance = ResourceRemoteInfoTailscaleRole.from_json(json)
# print the JSON string representation of the object
print(ResourceRemoteInfoTailscaleRole.to_json())

# convert the object into a dict
resource_remote_info_tailscale_role_dict = resource_remote_info_tailscale_role_instance.to_dict()
# create an instance of ResourceRemoteInfoTailscaleRole from a dict
resource_remote_info_tailscale_role_from_dict = ResourceRemoteInfoTailscaleRole.from_dict(resource_remote_info_tailscale_role_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


