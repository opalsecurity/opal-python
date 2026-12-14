# ResourceRemoteInfoAzureDevopsServiceConnection

Remote info for Azure DevOps Service Connection.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**service_connection_id** | **str** | The service connection id of the Azure DevOps Service Connection. | 

## Example

```python
from opal_security.models.resource_remote_info_azure_devops_service_connection import ResourceRemoteInfoAzureDevopsServiceConnection

# TODO update the JSON string below
json = "{}"
# create an instance of ResourceRemoteInfoAzureDevopsServiceConnection from a JSON string
resource_remote_info_azure_devops_service_connection_instance = ResourceRemoteInfoAzureDevopsServiceConnection.from_json(json)
# print the JSON string representation of the object
print(ResourceRemoteInfoAzureDevopsServiceConnection.to_json())

# convert the object into a dict
resource_remote_info_azure_devops_service_connection_dict = resource_remote_info_azure_devops_service_connection_instance.to_dict()
# create an instance of ResourceRemoteInfoAzureDevopsServiceConnection from a dict
resource_remote_info_azure_devops_service_connection_from_dict = ResourceRemoteInfoAzureDevopsServiceConnection.from_dict(resource_remote_info_azure_devops_service_connection_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


