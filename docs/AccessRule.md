# AccessRule

# Access Rule Object ### Description The `AccessRule` object is used to represent an access rule configuration.  ### Usage Example List access rules from the `GET /access-rules` endpoint, or retrieve a single access rule from the `GET /access-rules/{access_rule_id}` endpoint.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**access_rule_id** | **UUID** | The ID (group ID) of the access rule. | 
**name** | **str** | The name of the access rule. | 
**description** | **str** | A description of the group. | 
**admin_owner_id** | **UUID** | The ID of the owner of the group. | 
**status** | **str** | The status of the access rule. | 
**rule_clauses** | [**RuleClauses**](RuleClauses.md) | Tag-based CNF conditions. Present for tag-only rules, tags-as-query rules, and hybrids (tags AND an Opal Query). Empty &#x60;when.clauses&#x60; for pure Opal Query rules.  | 
**query** | [**OpalNodeQueryBody**](OpalNodeQueryBody.md) | Opal Query defining the user set when this rule uses one. For hybrids, both &#x60;ruleClauses&#x60; and &#x60;query&#x60; are set (AND). Omitted for tag-only rules and when the REST dialect cannot express the stored filter. Same NODE filter body as &#x60;POST /queries/run&#x60;.  | [optional] 
**uses_opal_query** | **bool** | True when the access rule stores an Opal Query (including hybrids). &#x60;query&#x60; is set when the REST dialect can express that filter; it is omitted for filters the API cannot express (e.g. risk, identity detection, agent fields). Rely on this flag, not only on whether &#x60;query&#x60; is present.  | [optional] 

## Example

```python
from opal_security.models.access_rule import AccessRule

# TODO update the JSON string below
json = "{}"
# create an instance of AccessRule from a JSON string
access_rule_instance = AccessRule.from_json(json)
# print the JSON string representation of the object
print(AccessRule.to_json())

# convert the object into a dict
access_rule_dict = access_rule_instance.to_dict()
# create an instance of AccessRule from a dict
access_rule_from_dict = AccessRule.from_dict(access_rule_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


