# IdpUserAttributeMappingList


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**mappings** | [**List[IdpUserAttributeMapping]**](IdpUserAttributeMapping.md) |  | 

## Example

```python
from opal_security.models.idp_user_attribute_mapping_list import IdpUserAttributeMappingList

# TODO update the JSON string below
json = "{}"
# create an instance of IdpUserAttributeMappingList from a JSON string
idp_user_attribute_mapping_list_instance = IdpUserAttributeMappingList.from_json(json)
# print the JSON string representation of the object
print(IdpUserAttributeMappingList.to_json())

# convert the object into a dict
idp_user_attribute_mapping_list_dict = idp_user_attribute_mapping_list_instance.to_dict()
# create an instance of IdpUserAttributeMappingList from a dict
idp_user_attribute_mapping_list_from_dict = IdpUserAttributeMappingList.from_dict(idp_user_attribute_mapping_list_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


