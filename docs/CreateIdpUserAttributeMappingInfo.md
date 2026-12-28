# CreateIdpUserAttributeMappingInfo

Information needed to create an `IdpUserAttributeMapping`.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**key** | **str** | The attribute key in the identity provider or HRIS. | 
**use_as** | [**IdpUserAttributeUseAsEnum**](IdpUserAttributeUseAsEnum.md) |  | 

## Example

```python
from opal_security.models.create_idp_user_attribute_mapping_info import CreateIdpUserAttributeMappingInfo

# TODO update the JSON string below
json = "{}"
# create an instance of CreateIdpUserAttributeMappingInfo from a JSON string
create_idp_user_attribute_mapping_info_instance = CreateIdpUserAttributeMappingInfo.from_json(json)
# print the JSON string representation of the object
print(CreateIdpUserAttributeMappingInfo.to_json())

# convert the object into a dict
create_idp_user_attribute_mapping_info_dict = create_idp_user_attribute_mapping_info_instance.to_dict()
# create an instance of CreateIdpUserAttributeMappingInfo from a dict
create_idp_user_attribute_mapping_info_from_dict = CreateIdpUserAttributeMappingInfo.from_dict(create_idp_user_attribute_mapping_info_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


