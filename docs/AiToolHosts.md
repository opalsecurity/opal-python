# AiToolHosts

# AiToolHosts Object ### Description One AI tool in the organization's catalog and the hosts that belong to it.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**key** | **str** |  | 
**hosts** | **List[str]** |  | 
**paths** | **List[str]** | Path prefixes the tool is limited to on its hosts, when it lives under a path of a host it shares (Microsoft 365 Copilot&#39;s &#x60;/chat&#x60;). Absent, the whole host is the tool. | [optional] 
**agent_patterns** | [**List[AiToolAgentPattern]**](AiToolAgentPattern.md) |  | [optional] 

## Example

```python
from opal_security.models.ai_tool_hosts import AiToolHosts

# TODO update the JSON string below
json = "{}"
# create an instance of AiToolHosts from a JSON string
ai_tool_hosts_instance = AiToolHosts.from_json(json)
# print the JSON string representation of the object
print(AiToolHosts.to_json())

# convert the object into a dict
ai_tool_hosts_dict = ai_tool_hosts_instance.to_dict()
# create an instance of AiToolHosts from a dict
ai_tool_hosts_from_dict = AiToolHosts.from_dict(ai_tool_hosts_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


