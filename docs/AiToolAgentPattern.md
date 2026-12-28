# AiToolAgentPattern

# AiToolAgentPattern Object ### Description A path on an AI tool's hosts that names an agent inside it.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**kind** | **str** |  | 
**path_regex** | **str** | Matches the page&#39;s path. Without &#x60;query_param&#x60;, its first capture group is the agent&#39;s id. | 
**query_param** | **str** | The query parameter that carries the agent&#39;s id on a matching path. | [optional] 
**exclude_ids** | **List[str]** | Ids the pattern matches that are pages of the tool, not agents (compared without case). | [optional] 

## Example

```python
from opal_security.models.ai_tool_agent_pattern import AiToolAgentPattern

# TODO update the JSON string below
json = "{}"
# create an instance of AiToolAgentPattern from a JSON string
ai_tool_agent_pattern_instance = AiToolAgentPattern.from_json(json)
# print the JSON string representation of the object
print(AiToolAgentPattern.to_json())

# convert the object into a dict
ai_tool_agent_pattern_dict = ai_tool_agent_pattern_instance.to_dict()
# create an instance of AiToolAgentPattern from a dict
ai_tool_agent_pattern_from_dict = AiToolAgentPattern.from_dict(ai_tool_agent_pattern_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


