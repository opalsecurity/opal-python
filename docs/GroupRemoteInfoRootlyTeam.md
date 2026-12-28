# GroupRemoteInfoRootlyTeam

Remote info for a Rootly team.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**team_id** | **str** | The id of the Rootly team. | 

## Example

```python
from opal_security.models.group_remote_info_rootly_team import GroupRemoteInfoRootlyTeam

# TODO update the JSON string below
json = "{}"
# create an instance of GroupRemoteInfoRootlyTeam from a JSON string
group_remote_info_rootly_team_instance = GroupRemoteInfoRootlyTeam.from_json(json)
# print the JSON string representation of the object
print(GroupRemoteInfoRootlyTeam.to_json())

# convert the object into a dict
group_remote_info_rootly_team_dict = group_remote_info_rootly_team_instance.to_dict()
# create an instance of GroupRemoteInfoRootlyTeam from a dict
group_remote_info_rootly_team_from_dict = GroupRemoteInfoRootlyTeam.from_dict(group_remote_info_rootly_team_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


