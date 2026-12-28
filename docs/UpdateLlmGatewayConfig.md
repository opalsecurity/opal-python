# UpdateLlmGatewayConfig

Partial update for AI gateway connection settings.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**base_url** | **str** | The gateway&#39;s Anthropic-compatible base URL. Omit to leave unchanged. | [optional] 
**headers** | [**List[LlmGatewayHeader]**](LlmGatewayHeader.md) | Replace the full set of extra headers. Omit to leave unchanged. | [optional] 

## Example

```python
from opal_security.models.update_llm_gateway_config import UpdateLlmGatewayConfig

# TODO update the JSON string below
json = "{}"
# create an instance of UpdateLlmGatewayConfig from a JSON string
update_llm_gateway_config_instance = UpdateLlmGatewayConfig.from_json(json)
# print the JSON string representation of the object
print(UpdateLlmGatewayConfig.to_json())

# convert the object into a dict
update_llm_gateway_config_dict = update_llm_gateway_config_instance.to_dict()
# create an instance of UpdateLlmGatewayConfig from a dict
update_llm_gateway_config_from_dict = UpdateLlmGatewayConfig.from_dict(update_llm_gateway_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


