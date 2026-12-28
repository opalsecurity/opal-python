# AgentActivityEvent

# AgentActivityEvent Object ### Description One activity event reported by an agent runtime: a Claude Code or Codex hook payload, a Cursor hook payload the Opal kit rewrote into the same shape, or the same shape sent by a custom harness, posted either by the hook itself or by a relay that batches them.  Only the fields below are read; everything else in the payload is parsed and **discarded**, never persisted. That includes `transcript_path` / `scratchpad_dir` (absolute paths on an employee's own laptop, which Opal cannot govern and should not be accumulating).  `prompt`, `tool_response` and `last_assistant_message` (the conversation content) are stored only when the sender collects them (`opal_content` on the event, or the `X-Opal-Content` header), the organization stores content, the client's conversation content setting is not Never, its Log switch is on, and Opal could read the client settings. Secrets in the shapes Opal recognizes are masked and each text is cut to the organization's limit before it is written. Otherwise they are discarded too.  `tool_input` IS now read and stored. It was previously discarded pending a data-handling decision; that decision has since been made, and without arguments no policy can name what a call acted on - a rule about a file path, a command family or a web domain refers to something that exists only inside `tool_input`.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**hook_event_name** | **str** | Which hook fired. A tool call: &#x60;PreToolUse&#x60;, &#x60;PostToolUse&#x60; or &#x60;PostToolUseFailure&#x60;. A prompt: &#x60;UserPromptSubmit&#x60;, with &#x60;prompt&#x60;. The end of a turn: &#x60;Stop&#x60; or &#x60;SubagentStop&#x60;, with &#x60;last_assistant_message&#x60;. &#x60;PermissionDenied&#x60; and any other name are stored as sent (cut to 128 bytes), but have no kind, so a list filtered by kind leaves them out. Names are case-sensitive: send them exactly as written here (&#x60;PreToolUse&#x60;, not &#x60;preToolUse&#x60;), or the event is stored but never checked. Only a single raw &#x60;PreToolUse&#x60; that is not marked &#x60;delivered_late&#x60; is answered with a decision. Required; an event with no name cannot be interpreted and the whole request is rejected. | 
**tool_input** | **Dict[str, object]** | The call&#39;s arguments, as the runtime sent them. Server-defined for an MCP tool; a fixed shape per built-in (&#x60;command&#x60; for Bash, &#x60;file_path&#x60; for Edit, &#x60;url&#x60; for WebFetch).  Stored as sent, and separately reduced to a normalized target the activity feed and policy can match on. The stored copy is the record of fact; the derived target is recomputed whenever the extractor improves.  Capped before storage. A capped payload is no longer valid JSON, so the row records that it was capped rather than leaving each reader to discover it by failing to parse.  A value that is not an object (Codex sends a string when a model&#39;s function arguments are not valid JSON) is stored as &#x60;{\&quot;raw\&quot;: &lt;value&gt;}&#x60; rather than rejected. | [optional] 
**session_id** | **str** | The agent session this event belongs to. Opaque to Opal. | [optional] 
**prompt_id** | **str** | Groups every tool call made under one user instruction, so a run can be read back as the instruction that caused it rather than as unrelated rows. | [optional] 
**turn_id** | **str** | Codex&#39;s id for one user turn. Codex sends no &#x60;prompt_id&#x60;, so for a Codex event this is stored as the prompt id. Together with &#x60;model&#x60;, and with no &#x60;prompt_id&#x60;, it also marks an event as coming from Codex when &#x60;opal_reported.client&#x60; is absent. | [optional] 
**model** | **str** | The model the runtime was using, as Codex reports it. Read to tell Codex from Claude Code. Stored only for Codex&#39;s &#x60;PostModelRequest&#x60;, in the row&#39;s details, with the request&#39;s &#x60;status&#x60; (&#x60;completed&#x60;, &#x60;failed&#x60; or &#x60;cancelled&#x60;), its &#x60;error&#x60; (redacted and cut to 1,000 characters) and its &#x60;token_usage&#x60; counts, all three read from the event&#39;s other fields whatever their type. | [optional] 
**cursor_version** | **str** | The Cursor version, which Cursor adds to every hook input. Read only to mark an event as coming from Cursor when &#x60;opal_reported.client&#x60; is absent; not stored. A Cursor tool-call event named &#x60;preToolUse&#x60;, &#x60;postToolUse&#x60; or &#x60;postToolUseFailure&#x60; is stored under the Claude Code name for the same event. | [optional] 
**delivered_late** | **bool** | Set on a &#x60;PreToolUse&#x60; or &#x60;PermissionRequest&#x60; that the sender sends again, with the same &#x60;tool_use_id&#x60; (or, without one, the same &#x60;session_id&#x60; and &#x60;opal_event_id&#x60;), after its live check failed (it timed out, or Opal could not be reached or answered with a server error). The client did not wait for Opal&#39;s answer, so the call already ran: the event is a record of it, never a check, and is never answered with a decision. When a row for the same call is already stored, the event is merged into it: the row keeps its verdict, is marked as delivered late, and takes any field it lacks from the event. A block, hold or deny on such a row was not applied. Otherwise the event is stored as an unchecked record, marked as delivered late. | [optional] 
**agent_id** | **str** | Set only when the call came from an autonomous subagent rather than the session a person is typing into. Stored as &#x60;subagent_id&#x60; - Opal&#39;s own &#x60;agent_id&#x60; already means something else. | [optional] 
**agent_type** | **str** | The subagent&#39;s type, e.g. &#x60;general-purpose&#x60;. Set alongside &#x60;agent_id&#x60;. | [optional] 
**spawned_agent_id** | **object** |  | [optional] 
**permission_mode** | **str** | The session&#39;s permission mode, e.g. &#x60;default&#x60;, &#x60;acceptEdits&#x60;, &#x60;bypassPermissions&#x60;. A session running &#x60;bypassPermissions&#x60; had no approval gate in front of any tool call it made. | [optional] 
**actor_email** | **str** | The identity the sender reports for this specific event. **Unverified**, the same as &#x60;X-Opal-Actor&#x60;, and used only when neither the API key nor that header identified a developer. An &#x60;http&#x60; hook cannot populate this; a &#x60;command&#x60;-type hook or a relay can (&#x60;$USER&#x60;, a hostname, &#x60;git config user.email&#x60;), which is why it is per-event rather than per-request - a relay can batch several developers. | [optional] 
**opal_reported** | [**AgentActivityOpalReported**](AgentActivityOpalReported.md) |  | [optional] 
**duration_ms** | **object** |  | [optional] 
**transcript_path** | **str** | Read at ingest **only** to parse an operating-system username out of, as the last-resort attribution step, and then discarded. The path itself is never stored: it is an absolute path on an employee&#39;s laptop and Opal has no business accumulating those. | [optional] 
**tool_name** | **str** | The tool invoked, for tool-scoped events. Empty for session-level events.  An MCP tool is named &#x60;mcp__&lt;server&gt;__&lt;tool&gt;&#x60;. The whole string is stored as sent, and the server and the tool are also stored in their own fields (see &#x60;mcp_server&#x60;).  Use the canonical names: &#x60;Bash&#x60; with &#x60;command&#x60;, &#x60;Read&#x60;, &#x60;Edit&#x60; or &#x60;Write&#x60; with &#x60;file_path&#x60;, &#x60;WebFetch&#x60; with &#x60;url&#x60;. Tool patterns in rules ignore case, but Opal works out a call&#39;s target only for MCP tools and a fixed list of exact, case-sensitive built-in names such as these, and the recommended shell rules match only a tool named &#x60;Bash&#x60; or &#x60;Shell&#x60; (in any case). | [optional] 
**mcp_server** | [**AgentActivityMcpServer**](AgentActivityMcpServer.md) |  | [optional] 
**opal_mcp_server** | [**AgentActivityOpalMcpServer**](AgentActivityOpalMcpServer.md) |  | [optional] 
**tool_use_id** | **str** | The tool invocation&#39;s id. It pairs a call&#39;s &#x60;PreToolUse&#x60; and &#x60;PostToolUse&#x60;, merges a late copy into the call&#39;s row, and with &#x60;hook_event_name&#x60; deduplicates a retried delivery. It must be unique across the organization, not just within a session (a UUID or a provider-issued id), because Opal matches it across every session and a reused id merges a new call into an old one. Absent on events that carry none, which are stored at-least-once unless they are a prompt or the end of a turn with &#x60;session_id&#x60; and &#x60;prompt_id&#x60;, or carry &#x60;opal_event_id&#x60;. | [optional] 
**opal_event_id** | **str** | An id the sender gives each event it holds for sending, used only for an event with no &#x60;tool_use_id&#x60;, and only when it is 8 to 64 letters, digits and dashes; otherwise ignored. A retried delivery or a late copy with the same id is stored once. A &#x60;PreToolUse&#x60;, &#x60;PostToolUse&#x60; or &#x60;PostToolUseFailure&#x60; is matched within its &#x60;session_id&#x60; and needs one. Any other event is matched across the whole organization, so its id must be unique there (a UUID). A prompt or the end of a turn that has &#x60;session_id&#x60; and &#x60;prompt_id&#x60; is keyed on those, and this id is ignored. It does not pair a call&#39;s &#x60;PreToolUse&#x60; and &#x60;PostToolUse&#x60;; only &#x60;tool_use_id&#x60; does. | [optional] 
**cwd** | **str** | The working directory the agent was operating in. | [optional] 
**timestamp** | **datetime** | When the client says the event occurred, in RFC 3339 (&#x60;2026-11-13T18:04:05Z&#x60;) only; any other value rejects the whole request with a 400. A time more than 30 days old or more than 5 minutes ahead is replaced with the time Opal received the event, because a client-controlled sort key is otherwise a way to pin rows to the top of every list. Defaults to receipt time when absent. | [optional] 
**prompt** | **object** |  | [optional] 
**tool_response** | **object** |  | [optional] 
**last_assistant_message** | **object** |  | [optional] 
**session_title** | **object** |  | [optional] 
**opal_content** | [**AgentActivityContentReport**](AgentActivityContentReport.md) |  | [optional] 
**opal_prompt_check** | [**AgentActivityPromptCheck**](AgentActivityPromptCheck.md) |  | [optional] 

## Example

```python
from opal_security.models.agent_activity_event import AgentActivityEvent

# TODO update the JSON string below
json = "{}"
# create an instance of AgentActivityEvent from a JSON string
agent_activity_event_instance = AgentActivityEvent.from_json(json)
# print the JSON string representation of the object
print(AgentActivityEvent.to_json())

# convert the object into a dict
agent_activity_event_dict = agent_activity_event_instance.to_dict()
# create an instance of AgentActivityEvent from a dict
agent_activity_event_from_dict = AgentActivityEvent.from_dict(agent_activity_event_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


