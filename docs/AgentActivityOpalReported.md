# AgentActivityOpalReported

# AgentActivityOpalReported Object ### Description What the sending machine says about who and what it is, added by the Opal hook script. Every field is optional and **unverified**: whoever controls the machine controls them. They can disagree, and Opal keeps every one that is present, each cut to a fixed length (254 characters for an email, 64 for `os_user`, 255 for `hostname`) with control characters removed.  The emails are also tried, in the order below and after the `X-Opal-Actor` header, to find the agent, so a person without a git email can still match through their Claude account.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**configured_email** | **str** | An email set by an administrator, an MDM profile or the installer. | [optional] 
**claude_account_email** | **str** | The email of the account Claude Code is signed in with, or, for a &#x60;claude_ai&#x60; event, the claude.ai account the page is signed in to. For a &#x60;claude_ai&#x60; event whose email domain is not the organization&#39;s, or is a consumer domain such as gmail.com, the event is kept off the person&#39;s Claude agent. | [optional] 
**codex_account_email** | **str** | The email of the ChatGPT account Codex is signed in with. | [optional] 
**codex_auth_mode** | **str** | How Codex is signed in, from &#x60;auth_mode&#x60; in its &#x60;auth.json&#x60;: &#x60;chatgpt&#x60; for a ChatGPT sign-in, &#x60;apikey&#x60; for an API key. In an organization that has turned on person agents, a Codex call from a person who owns no OpenAI agent creates \&quot;&lt;Name&gt;&#39;s ChatGPT\&quot; for a ChatGPT sign-in and \&quot;&lt;Name&gt;&#39;s OpenAI\&quot; for an API key. Without it, no agent is created. | [optional] 
**chatgpt_account_email** | **str** | The email of the ChatGPT account the sending runtime is signed in with. | [optional] 
**chatgpt_account_plan** | **str** | The plan of the ChatGPT account the sending runtime is signed in with, as ChatGPT names it: &#x60;free&#x60;, &#x60;plus&#x60; or &#x60;pro&#x60; for a personal account, &#x60;team&#x60;, &#x60;enterprise&#x60; or &#x60;edu&#x60; for a workspace. Used with &#x60;chatgpt_account_structure&#x60; and the account&#39;s email domain to tell personal ChatGPT use from the organization&#39;s own: in an organization that has turned on person agents, activity from a personal account goes to \&quot;&lt;Name&gt;&#39;s Personal ChatGPT\&quot; rather than the person&#39;s ChatGPT seat agent. Not stored. | [optional] 
**chatgpt_account_structure** | **str** | Whether that ChatGPT account is a &#x60;personal&#x60; account or a &#x60;workspace&#x60;, as ChatGPT reports it. Not stored. | [optional] 
**cursor_account_email** | **str** | The email of the account Cursor is signed in with, from the &#x60;user_email&#x60; of Cursor&#39;s hook input. Tried before the other emails here. | [optional] 
**client** | **str** | Which agent runtime sent the event: &#x60;claude_code&#x60;, &#x60;codex&#x60;, &#x60;cursor&#x60;, &#x60;cowork&#x60;, &#x60;openai_agents_python&#x60;, &#x60;openai_agents_js&#x60;, &#x60;chatgpt&#x60;, &#x60;chatgpt_workspace_agent&#x60; or &#x60;claude_ai&#x60; (Claude on claude.ai, reported by Opal&#39;s browser extension), or the name of a custom harness. The value is trimmed and lower-cased. A custom name must match &#x60;^[a-z0-9][a-z0-9_-]{0,63}$&#x60; and, once its &#x60;_&#x60; and &#x60;-&#x60; are removed, must not equal a built-in name, or an inference application name such as &#x60;claude-ai&#x60;, with its &#x60;_&#x60; and &#x60;-&#x60; removed (so &#x60;claude-code&#x60; and &#x60;co-work&#x60; are refused); any other value is stored as &#x60;unknown&#x60;. An admin registers a harness in Opal, under Agent Center &gt; Setup, and an organization can register up to 100. Policy rules match a custom harness the organization registered by its name with &#x60;_&#x60; replaced by &#x60;-&#x60; (&#x60;my_harness&#x60; as &#x60;my-harness&#x60;), and an unregistered one, or any custom harness while Opal cannot read the organization&#39;s client settings, as the application &#x60;unknown&#x60;. When absent, an event carrying &#x60;cursor_version&#x60; is Cursor, one carrying &#x60;turn_id&#x60; and &#x60;model&#x60; and no &#x60;prompt_id&#x60; is Codex, and anything else is Claude Code. | [optional] 
**git_email** | **str** | The machine&#39;s global &#x60;git config user.email&#x60;. | [optional] 
**os_user** | **str** | The operating-system username. Not used to find an agent. | [optional] 
**hostname** | **str** | The machine&#39;s name. The &#x60;X-Opal-Host&#x60; header wins when it names a different machine. | [optional] 
**git** | [**AgentActivityOpalReportedGit**](AgentActivityOpalReportedGit.md) |  | [optional] 

## Example

```python
from opal_security.models.agent_activity_opal_reported import AgentActivityOpalReported

# TODO update the JSON string below
json = "{}"
# create an instance of AgentActivityOpalReported from a JSON string
agent_activity_opal_reported_instance = AgentActivityOpalReported.from_json(json)
# print the JSON string representation of the object
print(AgentActivityOpalReported.to_json())

# convert the object into a dict
agent_activity_opal_reported_dict = agent_activity_opal_reported_instance.to_dict()
# create an instance of AgentActivityOpalReported from a dict
agent_activity_opal_reported_from_dict = AgentActivityOpalReported.from_dict(agent_activity_opal_reported_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


