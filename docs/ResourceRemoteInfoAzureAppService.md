# ResourceRemoteInfoAzureAppService

Remote info for Azure App Service (web app or function app).

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**resource_id** | **str** | The ARM resource ID of the app service. | 

## Example

```python
from opal_security.models.resource_remote_info_azure_app_service import ResourceRemoteInfoAzureAppService

# TODO update the JSON string below
json = "{}"
# create an instance of ResourceRemoteInfoAzureAppService from a JSON string
resource_remote_info_azure_app_service_instance = ResourceRemoteInfoAzureAppService.from_json(json)
# print the JSON string representation of the object
print(ResourceRemoteInfoAzureAppService.to_json())

# convert the object into a dict
resource_remote_info_azure_app_service_dict = resource_remote_info_azure_app_service_instance.to_dict()
# create an instance of ResourceRemoteInfoAzureAppService from a dict
resource_remote_info_azure_app_service_from_dict = ResourceRemoteInfoAzureAppService.from_dict(resource_remote_info_azure_app_service_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


