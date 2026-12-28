# ResourceRemoteInfoJenkinsItemRole

Remote info for Jenkins Item Role.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**role_name** | **str** | The role name of the Jenkins Item Role. | 

## Example

```python
from opal_security.models.resource_remote_info_jenkins_item_role import ResourceRemoteInfoJenkinsItemRole

# TODO update the JSON string below
json = "{}"
# create an instance of ResourceRemoteInfoJenkinsItemRole from a JSON string
resource_remote_info_jenkins_item_role_instance = ResourceRemoteInfoJenkinsItemRole.from_json(json)
# print the JSON string representation of the object
print(ResourceRemoteInfoJenkinsItemRole.to_json())

# convert the object into a dict
resource_remote_info_jenkins_item_role_dict = resource_remote_info_jenkins_item_role_instance.to_dict()
# create an instance of ResourceRemoteInfoJenkinsItemRole from a dict
resource_remote_info_jenkins_item_role_from_dict = ResourceRemoteInfoJenkinsItemRole.from_dict(resource_remote_info_jenkins_item_role_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


