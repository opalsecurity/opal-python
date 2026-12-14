# LlmGatewayConfig

AI gateway connection settings.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**base_url** | **str** | The gateway&#39;s Anthropic-compatible base URL (without &#x60;/v1/messages&#x60;). | 
**headers** | [**List[LlmGatewayHeader]**](LlmGatewayHeader.md) | Optional extra headers sent on every gateway call. | [optional] 

## Example

```python
from opal_security.models.llm_gateway_config import LlmGatewayConfig

# TODO update the JSON string below
json = "{}"
# create an instance of LlmGatewayConfig from a JSON string
llm_gateway_config_instance = LlmGatewayConfig.from_json(json)
# print the JSON string representation of the object
print(LlmGatewayConfig.to_json())

# convert the object into a dict
llm_gateway_config_dict = llm_gateway_config_instance.to_dict()
# create an instance of LlmGatewayConfig from a dict
llm_gateway_config_from_dict = LlmGatewayConfig.from_dict(llm_gateway_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


