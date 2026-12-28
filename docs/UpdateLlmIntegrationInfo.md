# UpdateLlmIntegrationInfo

Information needed to update an LLM integration. Omit `api_key` to leave the existing key unchanged. Omit `gateway` fields to leave them unchanged.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**api_key** | **str** | New API key. Write-only; never returned. Omit to leave unchanged. | [optional] 
**gateway** | [**UpdateLlmGatewayConfig**](UpdateLlmGatewayConfig.md) | Gateway fields to update when the integration type is &#x60;LLM_GATEWAY&#x60;. | [optional] 

## Example

```python
from opal_security.models.update_llm_integration_info import UpdateLlmIntegrationInfo

# TODO update the JSON string below
json = "{}"
# create an instance of UpdateLlmIntegrationInfo from a JSON string
update_llm_integration_info_instance = UpdateLlmIntegrationInfo.from_json(json)
# print the JSON string representation of the object
print(UpdateLlmIntegrationInfo.to_json())

# convert the object into a dict
update_llm_integration_info_dict = update_llm_integration_info_instance.to_dict()
# create an instance of UpdateLlmIntegrationInfo from a dict
update_llm_integration_info_from_dict = UpdateLlmIntegrationInfo.from_dict(update_llm_integration_info_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


