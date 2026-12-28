# EffectiveAccessPath

One path by which the principal reached the entity, principal side first.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**is_direct** | **bool** | True only for a single-hop plain grant: the one path a revoke push can remove. A revoke on access that also has a non-direct path leaves it in place and flags the item with &#x60;needs_remediation&#x60;.  | 
**hops** | [**List[EffectiveAccessHop]**](EffectiveAccessHop.md) |  | 

## Example

```python
from opal_security.models.effective_access_path import EffectiveAccessPath

# TODO update the JSON string below
json = "{}"
# create an instance of EffectiveAccessPath from a JSON string
effective_access_path_instance = EffectiveAccessPath.from_json(json)
# print the JSON string representation of the object
print(EffectiveAccessPath.to_json())

# convert the object into a dict
effective_access_path_dict = effective_access_path_instance.to_dict()
# create an instance of EffectiveAccessPath from a dict
effective_access_path_from_dict = EffectiveAccessPath.from_dict(effective_access_path_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


