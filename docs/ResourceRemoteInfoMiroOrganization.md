# ResourceRemoteInfoMiroOrganization

Remote info for Miro Organization.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**organization_id** | **str** | The organization id of the Miro Organization. | 

## Example

```python
from opal_security.models.resource_remote_info_miro_organization import ResourceRemoteInfoMiroOrganization

# TODO update the JSON string below
json = "{}"
# create an instance of ResourceRemoteInfoMiroOrganization from a JSON string
resource_remote_info_miro_organization_instance = ResourceRemoteInfoMiroOrganization.from_json(json)
# print the JSON string representation of the object
print(ResourceRemoteInfoMiroOrganization.to_json())

# convert the object into a dict
resource_remote_info_miro_organization_dict = resource_remote_info_miro_organization_instance.to_dict()
# create an instance of ResourceRemoteInfoMiroOrganization from a dict
resource_remote_info_miro_organization_from_dict = ResourceRemoteInfoMiroOrganization.from_dict(resource_remote_info_miro_organization_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


