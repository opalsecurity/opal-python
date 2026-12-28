# CustomAttribute

A custom attribute key/value pair attached to a resource or group.  The `values` array encoding depends on `value_type`: - `TEXT`: one or more plain strings. - `BOOLEAN`: a single-element array containing `\"true\"` or `\"false\"`. - `USERS`, `GROUPS`, `RESOURCES`: one or more UUID strings referencing the   respective entity type.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**key** | **str** | The name of the custom attribute. | 
**value_type** | [**CustomAttributeValueTypeEnum**](CustomAttributeValueTypeEnum.md) |  | 
**values** | **List[str]** | The attribute&#39;s value(s), encoded as strings. | 

## Example

```python
from opal_security.models.custom_attribute import CustomAttribute

# TODO update the JSON string below
json = "{}"
# create an instance of CustomAttribute from a JSON string
custom_attribute_instance = CustomAttribute.from_json(json)
# print the JSON string representation of the object
print(CustomAttribute.to_json())

# convert the object into a dict
custom_attribute_dict = custom_attribute_instance.to_dict()
# create an instance of CustomAttribute from a dict
custom_attribute_from_dict = CustomAttribute.from_dict(custom_attribute_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


