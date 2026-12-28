# ResourceRemoteInfoAzureDevopsPipeline

Remote info for Azure DevOps Pipeline.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**pipeline_id** | **str** | The pipeline id of the Azure DevOps Pipeline. | 

## Example

```python
from opal_security.models.resource_remote_info_azure_devops_pipeline import ResourceRemoteInfoAzureDevopsPipeline

# TODO update the JSON string below
json = "{}"
# create an instance of ResourceRemoteInfoAzureDevopsPipeline from a JSON string
resource_remote_info_azure_devops_pipeline_instance = ResourceRemoteInfoAzureDevopsPipeline.from_json(json)
# print the JSON string representation of the object
print(ResourceRemoteInfoAzureDevopsPipeline.to_json())

# convert the object into a dict
resource_remote_info_azure_devops_pipeline_dict = resource_remote_info_azure_devops_pipeline_instance.to_dict()
# create an instance of ResourceRemoteInfoAzureDevopsPipeline from a dict
resource_remote_info_azure_devops_pipeline_from_dict = ResourceRemoteInfoAzureDevopsPipeline.from_dict(resource_remote_info_azure_devops_pipeline_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


