# GroupRemoteInfoJenkinsGroup

Remote info for Jenkins Group.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**group_name** | **str** | The group name of the Jenkins Group. | 

## Example

```python
from opal_security.models.group_remote_info_jenkins_group import GroupRemoteInfoJenkinsGroup

# TODO update the JSON string below
json = "{}"
# create an instance of GroupRemoteInfoJenkinsGroup from a JSON string
group_remote_info_jenkins_group_instance = GroupRemoteInfoJenkinsGroup.from_json(json)
# print the JSON string representation of the object
print(GroupRemoteInfoJenkinsGroup.to_json())

# convert the object into a dict
group_remote_info_jenkins_group_dict = group_remote_info_jenkins_group_instance.to_dict()
# create an instance of GroupRemoteInfoJenkinsGroup from a dict
group_remote_info_jenkins_group_from_dict = GroupRemoteInfoJenkinsGroup.from_dict(group_remote_info_jenkins_group_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


