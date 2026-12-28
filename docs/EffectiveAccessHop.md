# EffectiveAccessHop

One edge of an access path as it was when the path was stored.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**kind** | [**EffectiveAccessHopKindEnum**](EffectiveAccessHopKindEnum.md) |  | 
**source_id** | **UUID** | The hop&#39;s source (the principal, or the group the previous hop landed on). | 
**source_type** | [**EntityTypeEnum**](EntityTypeEnum.md) |  | 
**target_id** | **UUID** | The hop&#39;s target. | 
**target_type** | [**EntityTypeEnum**](EntityTypeEnum.md) |  | 
**access_level_remote_id** | **str** | The edge&#39;s access level remote ID. | 
**granted_at** | **datetime** | When the edge was granted. | 
**expires_at** | **datetime** | When the edge expires. Null when it never expires. | [optional] 

## Example

```python
from opal_security.models.effective_access_hop import EffectiveAccessHop

# TODO update the JSON string below
json = "{}"
# create an instance of EffectiveAccessHop from a JSON string
effective_access_hop_instance = EffectiveAccessHop.from_json(json)
# print the JSON string representation of the object
print(EffectiveAccessHop.to_json())

# convert the object into a dict
effective_access_hop_dict = effective_access_hop_instance.to_dict()
# create an instance of EffectiveAccessHop from a dict
effective_access_hop_from_dict = EffectiveAccessHop.from_dict(effective_access_hop_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


