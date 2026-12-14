# AgentActivityClientSettings

# AgentActivityClientSettings Object ### Description How a client should send batched agent activity for this organization.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**batch_wait_seconds** | **float** | The minimum gap between two sends from one machine. Send at once when the last send was at least this long ago; otherwise wait until this long after the last send, and send what arrived meanwhile as one request. Between 0 and 300. | 
**max_events_per_request** | **int** | The most events one request to &#x60;/agent-activity&#x60; may carry. | 
**max_bytes_per_request** | **int** | The largest body, in bytes, &#x60;/agent-activity&#x60; accepts for a request with more than one event. A request with one event may be up to 1 MiB. | 
**max_requests_per_second** | **float** | The rate of batched requests one client should stay under. Can be below 1. | 
**burst_requests** | **int** | How many batched requests a client may send at once before the rate applies. At least 1. | 
**cache_seconds** | **int** | How long these settings may be kept before asking again. | 
**clients** | [**Dict[str, AgentActivityClientSetting]**](AgentActivityClientSetting.md) | What the organization chose on the Setup tab for each client that runs the hook, keyed by client (claude_code, codex, cursor). A client that is not listed keeps the defaults. | 
**session_intent** | **bool** | Whether the organization judges calls against what each session is for (intent-based access control). While it does, the kit sends each Claude Code session&#39;s start, with the git context of its folder, and its end. Absent means false. | [optional] 
**session_commands** | **bool** | Whether the kit&#39;s session commands (request, wait, task, status) work. True only while the organization both judges calls against session intent and shows it; until then they answer as an unknown command. Absent means false. | [optional] 
**ai_sightings** | **bool** | Whether the organization stores AI tool sightings from the browser extension (&#x60;/agent-activity/ai-sightings&#x60;). Absent or false, the extension sends none. | [optional] 
**ai_tools** | [**List[AiToolHosts]**](AiToolHosts.md) | The organization&#39;s catalog of AI tools (Opal&#39;s defaults with the organization&#39;s changes), sent while &#x60;ai_sightings&#x60; is true. The extension reports a page only when its host is one of these hosts or a subdomain of one. | [optional] 
**dev_capture** | **bool** | True only when Opal runs in dev or locally, sent while &#x60;ai_sightings&#x60; is true. The extension then also sends what it captured about each page, for the team to judge what is worth keeping. | [optional] 
**account_hash_key** | **str** | The organization&#39;s key for hashing account addresses (base64, 32 bytes), sent while &#x60;ai_sightings&#x60; is true. The extension sends HMAC-SHA256 of an address under it as &#x60;account_hash&#x60;. | [optional] 

## Example

```python
from opal_security.models.agent_activity_client_settings import AgentActivityClientSettings

# TODO update the JSON string below
json = "{}"
# create an instance of AgentActivityClientSettings from a JSON string
agent_activity_client_settings_instance = AgentActivityClientSettings.from_json(json)
# print the JSON string representation of the object
print(AgentActivityClientSettings.to_json())

# convert the object into a dict
agent_activity_client_settings_dict = agent_activity_client_settings_instance.to_dict()
# create an instance of AgentActivityClientSettings from a dict
agent_activity_client_settings_from_dict = AgentActivityClientSettings.from_dict(agent_activity_client_settings_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


