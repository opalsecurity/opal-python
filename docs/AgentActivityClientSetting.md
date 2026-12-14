# AgentActivityClientSetting

# AgentActivityClientSetting Object ### Description What the organization chose for one client that runs the hook.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**reports_tool_calls** | **bool** | Whether the client reports tool calls. When false its hook sends nothing and lets every tool call run, and Opal stores nothing the client still sends. | 
**conversation_content** | **str** | Who decides whether the client&#39;s conversation content (prompts, what each tool returned, the model&#39;s replies) is sent and stored. &#x60;always&#x60; sends it from every machine; &#x60;never&#x60; sends none, even from a machine installed with --content, and Opal stores none; &#x60;person_decides&#x60; leaves it to whether the machine was installed with --content. For codex it is the prompts and replies the Codex hooks send, unless the Codex kit was rendered with --no-prompts. Absent for a client that sends no conversation content. | [optional] 
**prompt_secrets** | **str** | What the client&#39;s hook does with a prompt it finds a secret in, on the machine, before the prompt goes on. &#x60;block&#x60; (the client&#39;s mode enforces and the organization enforces client policy) stops a prompt that holds a credential recognized by its shape, and flags one that holds only a secret recognized by its name. &#x60;flag&#x60; (any other mode that reports) lets the prompt go on. Either way the hook reports the prompt with &#x60;opal_prompt_check&#x60;. Absent for a client that reports nothing (Off), and from an Opal that predates the check; the hook then does not look. ChatGPT&#39;s browser extension follows it the same way in the page, with Enforce meaning only this check. It reports a stopped prompt as a denied &#x60;SubmitPrompt&#x60; call, and a flagged one with &#x60;opal_prompt_check&#x60;. | [optional] 

## Example

```python
from opal_security.models.agent_activity_client_setting import AgentActivityClientSetting

# TODO update the JSON string below
json = "{}"
# create an instance of AgentActivityClientSetting from a JSON string
agent_activity_client_setting_instance = AgentActivityClientSetting.from_json(json)
# print the JSON string representation of the object
print(AgentActivityClientSetting.to_json())

# convert the object into a dict
agent_activity_client_setting_dict = agent_activity_client_setting_instance.to_dict()
# create an instance of AgentActivityClientSetting from a dict
agent_activity_client_setting_from_dict = AgentActivityClientSetting.from_dict(agent_activity_client_setting_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


