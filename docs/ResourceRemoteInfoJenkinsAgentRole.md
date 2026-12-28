# ResourceRemoteInfoJenkinsAgentRole

Remote info for Jenkins Agent Role.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**role_name** | **str** | The role name of the Jenkins Agent Role. | 

## Example

```python
from opal_security.models.resource_remote_info_jenkins_agent_role import ResourceRemoteInfoJenkinsAgentRole

# TODO update the JSON string below
json = "{}"
# create an instance of ResourceRemoteInfoJenkinsAgentRole from a JSON string
resource_remote_info_jenkins_agent_role_instance = ResourceRemoteInfoJenkinsAgentRole.from_json(json)
# print the JSON string representation of the object
print(ResourceRemoteInfoJenkinsAgentRole.to_json())

# convert the object into a dict
resource_remote_info_jenkins_agent_role_dict = resource_remote_info_jenkins_agent_role_instance.to_dict()
# create an instance of ResourceRemoteInfoJenkinsAgentRole from a dict
resource_remote_info_jenkins_agent_role_from_dict = ResourceRemoteInfoJenkinsAgentRole.from_dict(resource_remote_info_jenkins_agent_role_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


