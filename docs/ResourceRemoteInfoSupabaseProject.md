# ResourceRemoteInfoSupabaseProject

Remote info for Supabase Project.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**project_ref** | **str** | The project ref of the Supabase Project. | 

## Example

```python
from opal_security.models.resource_remote_info_supabase_project import ResourceRemoteInfoSupabaseProject

# TODO update the JSON string below
json = "{}"
# create an instance of ResourceRemoteInfoSupabaseProject from a JSON string
resource_remote_info_supabase_project_instance = ResourceRemoteInfoSupabaseProject.from_json(json)
# print the JSON string representation of the object
print(ResourceRemoteInfoSupabaseProject.to_json())

# convert the object into a dict
resource_remote_info_supabase_project_dict = resource_remote_info_supabase_project_instance.to_dict()
# create an instance of ResourceRemoteInfoSupabaseProject from a dict
resource_remote_info_supabase_project_from_dict = ResourceRemoteInfoSupabaseProject.from_dict(resource_remote_info_supabase_project_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


