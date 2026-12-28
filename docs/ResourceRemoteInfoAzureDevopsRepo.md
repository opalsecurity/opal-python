# ResourceRemoteInfoAzureDevopsRepo

Remote info for Azure DevOps Repository.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**repository_id** | **str** | The repository id of the Azure DevOps Repository. | 

## Example

```python
from opal_security.models.resource_remote_info_azure_devops_repo import ResourceRemoteInfoAzureDevopsRepo

# TODO update the JSON string below
json = "{}"
# create an instance of ResourceRemoteInfoAzureDevopsRepo from a JSON string
resource_remote_info_azure_devops_repo_instance = ResourceRemoteInfoAzureDevopsRepo.from_json(json)
# print the JSON string representation of the object
print(ResourceRemoteInfoAzureDevopsRepo.to_json())

# convert the object into a dict
resource_remote_info_azure_devops_repo_dict = resource_remote_info_azure_devops_repo_instance.to_dict()
# create an instance of ResourceRemoteInfoAzureDevopsRepo from a dict
resource_remote_info_azure_devops_repo_from_dict = ResourceRemoteInfoAzureDevopsRepo.from_dict(resource_remote_info_azure_devops_repo_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


