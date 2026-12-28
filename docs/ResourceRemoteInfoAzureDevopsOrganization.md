# ResourceRemoteInfoAzureDevopsOrganization

Remote info for Azure DevOps Organization.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**organization_id** | **str** | The organization id of the Azure DevOps Organization. | 

## Example

```python
from opal_security.models.resource_remote_info_azure_devops_organization import ResourceRemoteInfoAzureDevopsOrganization

# TODO update the JSON string below
json = "{}"
# create an instance of ResourceRemoteInfoAzureDevopsOrganization from a JSON string
resource_remote_info_azure_devops_organization_instance = ResourceRemoteInfoAzureDevopsOrganization.from_json(json)
# print the JSON string representation of the object
print(ResourceRemoteInfoAzureDevopsOrganization.to_json())

# convert the object into a dict
resource_remote_info_azure_devops_organization_dict = resource_remote_info_azure_devops_organization_instance.to_dict()
# create an instance of ResourceRemoteInfoAzureDevopsOrganization from a dict
resource_remote_info_azure_devops_organization_from_dict = ResourceRemoteInfoAzureDevopsOrganization.from_dict(resource_remote_info_azure_devops_organization_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


