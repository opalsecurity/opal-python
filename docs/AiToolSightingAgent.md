# AiToolSightingAgent

# AiToolSightingAgent Object ### Description An agent inside an AI tool that the page's address named, such as a custom GPT or a Claude project, matched by one of the tool's agent patterns.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**kind** | **str** | The kind of agent, one of the tool&#39;s agent pattern kinds. | 
**id** | **str** | The agent&#39;s id, the pattern&#39;s first capture group. | 

## Example

```python
from opal_security.models.ai_tool_sighting_agent import AiToolSightingAgent

# TODO update the JSON string below
json = "{}"
# create an instance of AiToolSightingAgent from a JSON string
ai_tool_sighting_agent_instance = AiToolSightingAgent.from_json(json)
# print the JSON string representation of the object
print(AiToolSightingAgent.to_json())

# convert the object into a dict
ai_tool_sighting_agent_dict = ai_tool_sighting_agent_instance.to_dict()
# create an instance of AiToolSightingAgent from a dict
ai_tool_sighting_agent_from_dict = AiToolSightingAgent.from_dict(ai_tool_sighting_agent_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


