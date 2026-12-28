# EffectiveAccessHopKindEnum

How one hop of an access path grants access. GRANT is a plain grant from the principal to the entity; MEMBERSHIP is membership in a group; INHERITANCE is access inherited from a parent resource; END_SYSTEM_NESTED is nesting or inheritance that exists in the end system, not in Opal, so a revoke push would report the access removed while it remains. 

## Enum

* `GRANT` (value: `'GRANT'`)

* `MEMBERSHIP` (value: `'MEMBERSHIP'`)

* `INHERITANCE` (value: `'INHERITANCE'`)

* `END_SYSTEM_NESTED` (value: `'END_SYSTEM_NESTED'`)

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


