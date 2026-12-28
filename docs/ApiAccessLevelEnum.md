# ApiAccessLevelEnum

The access level of an API token. AGENT_HOOKS tokens are made only by the Claude Code hook kit's browser sign-in and can only report agent activity. INFERENCE_HOOK tokens are made only on the Inference hooks setup page and can only call the inference hook endpoints. AGENT_GATEWAY tokens are made only by Setup > LiteLLM and can only reach one LiteLLM gateway's routes. None of these can be created through this API.

## Enum

* `READ_ONLY` (value: `'READ_ONLY'`)

* `FULL_ACCESS` (value: `'FULL_ACCESS'`)

* `AGENT_HOOKS` (value: `'AGENT_HOOKS'`)

* `INFERENCE_HOOK` (value: `'INFERENCE_HOOK'`)

* `AGENT_GATEWAY` (value: `'AGENT_GATEWAY'`)

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


