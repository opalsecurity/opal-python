# CustomAttributesList

A list of custom attributes.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**custom_attributes** | [**List[CustomAttribute]**](CustomAttribute.md) |  | 

## Example

```python
from opal_security.models.custom_attributes_list import CustomAttributesList

# TODO update the JSON string below
json = "{}"
# create an instance of CustomAttributesList from a JSON string
custom_attributes_list_instance = CustomAttributesList.from_json(json)
# print the JSON string representation of the object
print(CustomAttributesList.to_json())

# convert the object into a dict
custom_attributes_list_dict = custom_attributes_list_instance.to_dict()
# create an instance of CustomAttributesList from a dict
custom_attributes_list_from_dict = CustomAttributesList.from_dict(custom_attributes_list_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


