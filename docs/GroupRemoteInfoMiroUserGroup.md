# GroupRemoteInfoMiroUserGroup

Remote info for Miro User Group.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**user_group_id** | **str** | The user group id of the Miro User Group. | 

## Example

```python
from opal_security.models.group_remote_info_miro_user_group import GroupRemoteInfoMiroUserGroup

# TODO update the JSON string below
json = "{}"
# create an instance of GroupRemoteInfoMiroUserGroup from a JSON string
group_remote_info_miro_user_group_instance = GroupRemoteInfoMiroUserGroup.from_json(json)
# print the JSON string representation of the object
print(GroupRemoteInfoMiroUserGroup.to_json())

# convert the object into a dict
group_remote_info_miro_user_group_dict = group_remote_info_miro_user_group_instance.to_dict()
# create an instance of GroupRemoteInfoMiroUserGroup from a dict
group_remote_info_miro_user_group_from_dict = GroupRemoteInfoMiroUserGroup.from_dict(group_remote_info_miro_user_group_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


