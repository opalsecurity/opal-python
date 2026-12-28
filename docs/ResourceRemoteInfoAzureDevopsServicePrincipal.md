# ResourceRemoteInfoAzureDevopsServicePrincipal

Remote info for Azure DevOps Service Principal.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**service_principal_id** | **str** | The service principal id of the Azure DevOps Service Principal. | 

## Example

```python
from opal_security.models.resource_remote_info_azure_devops_service_principal import ResourceRemoteInfoAzureDevopsServicePrincipal

# TODO update the JSON string below
json = "{}"
# create an instance of ResourceRemoteInfoAzureDevopsServicePrincipal from a JSON string
resource_remote_info_azure_devops_service_principal_instance = ResourceRemoteInfoAzureDevopsServicePrincipal.from_json(json)
# print the JSON string representation of the object
print(ResourceRemoteInfoAzureDevopsServicePrincipal.to_json())

# convert the object into a dict
resource_remote_info_azure_devops_service_principal_dict = resource_remote_info_azure_devops_service_principal_instance.to_dict()
# create an instance of ResourceRemoteInfoAzureDevopsServicePrincipal from a dict
resource_remote_info_azure_devops_service_principal_from_dict = ResourceRemoteInfoAzureDevopsServicePrincipal.from_dict(resource_remote_info_azure_devops_service_principal_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


