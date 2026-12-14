# CreateLlmIntegrationInfo

Information needed to create an LLM integration.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | [**LlmIntegrationType**](LlmIntegrationType.md) |  | 
**api_key** | **str** | The provider API key. Write-only; never returned by the API. | 
**gateway** | [**LlmGatewayConfig**](LlmGatewayConfig.md) | Required when &#x60;type&#x60; is &#x60;LLM_GATEWAY&#x60;. Must be omitted for other types. | [optional] 

## Example

```python
from opal_security.models.create_llm_integration_info import CreateLlmIntegrationInfo

# TODO update the JSON string below
json = "{}"
# create an instance of CreateLlmIntegrationInfo from a JSON string
create_llm_integration_info_instance = CreateLlmIntegrationInfo.from_json(json)
# print the JSON string representation of the object
print(CreateLlmIntegrationInfo.to_json())

# convert the object into a dict
create_llm_integration_info_dict = create_llm_integration_info_instance.to_dict()
# create an instance of CreateLlmIntegrationInfo from a dict
create_llm_integration_info_from_dict = CreateLlmIntegrationInfo.from_dict(create_llm_integration_info_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


