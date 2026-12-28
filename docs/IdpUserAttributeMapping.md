# IdpUserAttributeMapping

# IdpUserAttributeMapping Object ### Description An attribute Opal imports from an identity provider or HRIS app, and the Opal user field it is stored in. A `CUSTOM` mapping is imported as a user tag.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **UUID** | The ID of the mapping. | 
**app_id** | **UUID** | The ID of the identity provider or HRIS app. | 
**key** | **str** | The attribute key in the identity provider or HRIS. | 
**use_as** | [**IdpUserAttributeUseAsEnum**](IdpUserAttributeUseAsEnum.md) |  | 

## Example

```python
from opal_security.models.idp_user_attribute_mapping import IdpUserAttributeMapping

# TODO update the JSON string below
json = "{}"
# create an instance of IdpUserAttributeMapping from a JSON string
idp_user_attribute_mapping_instance = IdpUserAttributeMapping.from_json(json)
# print the JSON string representation of the object
print(IdpUserAttributeMapping.to_json())

# convert the object into a dict
idp_user_attribute_mapping_dict = idp_user_attribute_mapping_instance.to_dict()
# create an instance of IdpUserAttributeMapping from a dict
idp_user_attribute_mapping_from_dict = IdpUserAttributeMapping.from_dict(idp_user_attribute_mapping_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


