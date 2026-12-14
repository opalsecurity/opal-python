# GroupRemoteInfoMiroTeam

Remote info for Miro Team.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**team_id** | **str** | The team id of the Miro Team. | 

## Example

```python
from opal_security.models.group_remote_info_miro_team import GroupRemoteInfoMiroTeam

# TODO update the JSON string below
json = "{}"
# create an instance of GroupRemoteInfoMiroTeam from a JSON string
group_remote_info_miro_team_instance = GroupRemoteInfoMiroTeam.from_json(json)
# print the JSON string representation of the object
print(GroupRemoteInfoMiroTeam.to_json())

# convert the object into a dict
group_remote_info_miro_team_dict = group_remote_info_miro_team_instance.to_dict()
# create an instance of GroupRemoteInfoMiroTeam from a dict
group_remote_info_miro_team_from_dict = GroupRemoteInfoMiroTeam.from_dict(group_remote_info_miro_team_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


