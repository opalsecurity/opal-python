# LlmIntegration

An org-level AI provider credential integration. Secret values such as `api_key` and gateway header values are write-only and never returned.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**llm_integration_id** | **UUID** | The ID of the LLM integration. | 
**type** | [**LlmIntegrationType**](LlmIntegrationType.md) |  | 
**gateway** | [**LlmGatewayInfo**](LlmGatewayInfo.md) | Present when &#x60;type&#x60; is &#x60;LLM_GATEWAY&#x60;. Includes non-secret gateway settings only. | [optional] 

## Example

```python
from opal_security.models.llm_integration import LlmIntegration

# TODO update the JSON string below
json = "{}"
# create an instance of LlmIntegration from a JSON string
llm_integration_instance = LlmIntegration.from_json(json)
# print the JSON string representation of the object
print(LlmIntegration.to_json())

# convert the object into a dict
llm_integration_dict = llm_integration_instance.to_dict()
# create an instance of LlmIntegration from a dict
llm_integration_from_dict = LlmIntegration.from_dict(llm_integration_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


