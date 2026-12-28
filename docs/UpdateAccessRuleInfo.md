# UpdateAccessRuleInfo

# UpdateAccessRuleInfo Object ### Description The `UpdateAccessRuleInfo` object is used as an input to the UpdateAccessRule and CreateAccessRule API.  Provide at least one of `ruleClauses` (tag CNF) or `query` (Opal Query). Sending both stores them as AND. PUT replaces the whole condition from the body: omit a side to clear it. Empty `ruleClauses` next to `query` (as GET returns for query-only rules) is treated as absent.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** | The name of the access rule. | 
**description** | **str** | A description of the group. | 
**admin_owner_id** | **UUID** | The ID of the owner of the group. | 
**status** | **str** | The status of the access rule. | 
**rule_clauses** | [**RuleClauses**](RuleClauses.md) | Tag-based CNF conditions. May be sent with &#x60;query&#x60; (AND). On PUT, omitting this field while sending &#x60;query&#x60; clears tags.  | [optional] 
**query** | [**OpalNodeQueryBody**](OpalNodeQueryBody.md) | Opal Query defining the user set (same NODE filter body as &#x60;POST /queries/run&#x60;). May be sent with &#x60;ruleClauses&#x60; (AND). On PUT, omitting this field while sending &#x60;ruleClauses&#x60; clears the query. Nested AND/OR, job title / team / manager, and has-access filters are supported.  | [optional] 

## Example

```python
from opal_security.models.update_access_rule_info import UpdateAccessRuleInfo

# TODO update the JSON string below
json = "{}"
# create an instance of UpdateAccessRuleInfo from a JSON string
update_access_rule_info_instance = UpdateAccessRuleInfo.from_json(json)
# print the JSON string representation of the object
print(UpdateAccessRuleInfo.to_json())

# convert the object into a dict
update_access_rule_info_dict = update_access_rule_info_instance.to_dict()
# create an instance of UpdateAccessRuleInfo from a dict
update_access_rule_info_from_dict = UpdateAccessRuleInfo.from_dict(update_access_rule_info_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


