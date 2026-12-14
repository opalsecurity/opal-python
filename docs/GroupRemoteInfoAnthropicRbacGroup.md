# GroupRemoteInfoAnthropicRbacGroup

Remote info for an Anthropic RBAC group.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**group_id** | **str** | The id of the RBAC group. | 

## Example

```python
from opal_security.models.group_remote_info_anthropic_rbac_group import GroupRemoteInfoAnthropicRbacGroup

# TODO update the JSON string below
json = "{}"
# create an instance of GroupRemoteInfoAnthropicRbacGroup from a JSON string
group_remote_info_anthropic_rbac_group_instance = GroupRemoteInfoAnthropicRbacGroup.from_json(json)
# print the JSON string representation of the object
print(GroupRemoteInfoAnthropicRbacGroup.to_json())

# convert the object into a dict
group_remote_info_anthropic_rbac_group_dict = group_remote_info_anthropic_rbac_group_instance.to_dict()
# create an instance of GroupRemoteInfoAnthropicRbacGroup from a dict
group_remote_info_anthropic_rbac_group_from_dict = GroupRemoteInfoAnthropicRbacGroup.from_dict(group_remote_info_anthropic_rbac_group_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


