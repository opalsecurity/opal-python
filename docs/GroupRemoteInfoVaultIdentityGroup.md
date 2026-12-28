# GroupRemoteInfoVaultIdentityGroup

Remote info for Vault identity group.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**group_id** | **str** | The id of the Vault identity group. | 

## Example

```python
from opal_security.models.group_remote_info_vault_identity_group import GroupRemoteInfoVaultIdentityGroup

# TODO update the JSON string below
json = "{}"
# create an instance of GroupRemoteInfoVaultIdentityGroup from a JSON string
group_remote_info_vault_identity_group_instance = GroupRemoteInfoVaultIdentityGroup.from_json(json)
# print the JSON string representation of the object
print(GroupRemoteInfoVaultIdentityGroup.to_json())

# convert the object into a dict
group_remote_info_vault_identity_group_dict = group_remote_info_vault_identity_group_instance.to_dict()
# create an instance of GroupRemoteInfoVaultIdentityGroup from a dict
group_remote_info_vault_identity_group_from_dict = GroupRemoteInfoVaultIdentityGroup.from_dict(group_remote_info_vault_identity_group_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


