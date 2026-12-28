# ResourceRemoteInfoAnthropicRbacRole

Remote info for an Anthropic RBAC role.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**role_id** | **str** | The id of the RBAC role. | 

## Example

```python
from opal_security.models.resource_remote_info_anthropic_rbac_role import ResourceRemoteInfoAnthropicRbacRole

# TODO update the JSON string below
json = "{}"
# create an instance of ResourceRemoteInfoAnthropicRbacRole from a JSON string
resource_remote_info_anthropic_rbac_role_instance = ResourceRemoteInfoAnthropicRbacRole.from_json(json)
# print the JSON string representation of the object
print(ResourceRemoteInfoAnthropicRbacRole.to_json())

# convert the object into a dict
resource_remote_info_anthropic_rbac_role_dict = resource_remote_info_anthropic_rbac_role_instance.to_dict()
# create an instance of ResourceRemoteInfoAnthropicRbacRole from a dict
resource_remote_info_anthropic_rbac_role_from_dict = ResourceRemoteInfoAnthropicRbacRole.from_dict(resource_remote_info_anthropic_rbac_role_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


