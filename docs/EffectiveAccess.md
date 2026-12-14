# EffectiveAccess

A principal's effective access to an entity at one access level, as of a snapshot, with every path that granted it. Rows are write-once evidence: they describe the access as it was at `snapshot_at`, not the live graph. 

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**effective_access_snapshot_id** | **UUID** | The snapshot ID (&#x60;target_id&#x60; of an EFFECTIVE_ACCESS campaign item). | 
**snapshot_at** | **datetime** | When the paths were captured from the live graph. | 
**principal_id** | **UUID** |  | 
**principal_type** | [**EntityTypeEnum**](EntityTypeEnum.md) |  | 
**entity_id** | **UUID** |  | 
**entity_type** | [**EntityTypeEnum**](EntityTypeEnum.md) |  | 
**access_level_remote_id** | **str** |  | 
**effective_expiration** | **datetime** | The latest expiry across the paths as of the snapshot. Null when a path never expires.  | [optional] 
**paths** | [**List[EffectiveAccessPath]**](EffectiveAccessPath.md) |  | 

## Example

```python
from opal_security.models.effective_access import EffectiveAccess

# TODO update the JSON string below
json = "{}"
# create an instance of EffectiveAccess from a JSON string
effective_access_instance = EffectiveAccess.from_json(json)
# print the JSON string representation of the object
print(EffectiveAccess.to_json())

# convert the object into a dict
effective_access_dict = effective_access_instance.to_dict()
# create an instance of EffectiveAccess from a dict
effective_access_from_dict = EffectiveAccess.from_dict(effective_access_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


