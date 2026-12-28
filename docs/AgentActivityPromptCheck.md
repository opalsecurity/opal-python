# AgentActivityPromptCheck

# AgentActivityPromptCheck Object ### Description What Opal's hook kit found when it looked for secrets in a prompt on the machine, before the prompt went on (`UserPromptSubmit`). Sent only for a prompt it found a secret in. The prompt's text is sent with it only when the sender collects conversation content, already masked. ChatGPT's browser extension sends it, flagged, for a prompt it let go on; a prompt it stopped is a denied `SubmitPrompt` call instead.  Read only on a `UserPromptSubmit` event. The prompt's row is stored with the outcome as its decision (`FLAGGED` or `BLOCKED`) and the kinds as its reason, and the activity list shows it. A client whose mode records only what Opal acted on (Enforce only) has these prompts stored and its other prompts dropped. An outcome other than the two below, or no kind Opal can read, is ignored, and the prompt is stored as any other.  Reserved for Opal's hook kits. Opal takes the outcome on the sender's word alone, so a custom harness must not send it.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**outcome** | **str** | &#x60;blocked&#x60; when the kit stopped the prompt before it reached the model, &#x60;flagged&#x60; when it let the prompt go on. | [optional] 
**kinds** | **List[str]** | The kinds of secret found, as Opal&#39;s redaction names them (&#x60;github_token&#x60;, &#x60;aws_access_key_id&#x60;, &#x60;env_secret&#x60;, ...). Never the secret itself. | [optional] 

## Example

```python
from opal_security.models.agent_activity_prompt_check import AgentActivityPromptCheck

# TODO update the JSON string below
json = "{}"
# create an instance of AgentActivityPromptCheck from a JSON string
agent_activity_prompt_check_instance = AgentActivityPromptCheck.from_json(json)
# print the JSON string representation of the object
print(AgentActivityPromptCheck.to_json())

# convert the object into a dict
agent_activity_prompt_check_dict = agent_activity_prompt_check_instance.to_dict()
# create an instance of AgentActivityPromptCheck from a dict
agent_activity_prompt_check_from_dict = AgentActivityPromptCheck.from_dict(agent_activity_prompt_check_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


