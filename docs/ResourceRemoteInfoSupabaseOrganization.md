# ResourceRemoteInfoSupabaseOrganization

Remote info for Supabase Organization.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**organization_slug** | **str** | The organization slug of the Supabase Organization. | 

## Example

```python
from opal_security.models.resource_remote_info_supabase_organization import ResourceRemoteInfoSupabaseOrganization

# TODO update the JSON string below
json = "{}"
# create an instance of ResourceRemoteInfoSupabaseOrganization from a JSON string
resource_remote_info_supabase_organization_instance = ResourceRemoteInfoSupabaseOrganization.from_json(json)
# print the JSON string representation of the object
print(ResourceRemoteInfoSupabaseOrganization.to_json())

# convert the object into a dict
resource_remote_info_supabase_organization_dict = resource_remote_info_supabase_organization_instance.to_dict()
# create an instance of ResourceRemoteInfoSupabaseOrganization from a dict
resource_remote_info_supabase_organization_from_dict = ResourceRemoteInfoSupabaseOrganization.from_dict(resource_remote_info_supabase_organization_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


