# ResourceRemoteInfoAzureDevopsProject

Remote info for Azure DevOps Project.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**project_id** | **str** | The project id of the Azure DevOps Project. | 

## Example

```python
from opal_security.models.resource_remote_info_azure_devops_project import ResourceRemoteInfoAzureDevopsProject

# TODO update the JSON string below
json = "{}"
# create an instance of ResourceRemoteInfoAzureDevopsProject from a JSON string
resource_remote_info_azure_devops_project_instance = ResourceRemoteInfoAzureDevopsProject.from_json(json)
# print the JSON string representation of the object
print(ResourceRemoteInfoAzureDevopsProject.to_json())

# convert the object into a dict
resource_remote_info_azure_devops_project_dict = resource_remote_info_azure_devops_project_instance.to_dict()
# create an instance of ResourceRemoteInfoAzureDevopsProject from a dict
resource_remote_info_azure_devops_project_from_dict = ResourceRemoteInfoAzureDevopsProject.from_dict(resource_remote_info_azure_devops_project_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


