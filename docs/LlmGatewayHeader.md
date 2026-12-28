# LlmGatewayHeader

An extra header sent on every AI gateway call.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** | The header name. | 
**value** | **str** | The header value. Write-only; never returned by the API. | 

## Example

```python
from opal_security.models.llm_gateway_header import LlmGatewayHeader

# TODO update the JSON string below
json = "{}"
# create an instance of LlmGatewayHeader from a JSON string
llm_gateway_header_instance = LlmGatewayHeader.from_json(json)
# print the JSON string representation of the object
print(LlmGatewayHeader.to_json())

# convert the object into a dict
llm_gateway_header_dict = llm_gateway_header_instance.to_dict()
# create an instance of LlmGatewayHeader from a dict
llm_gateway_header_from_dict = LlmGatewayHeader.from_dict(llm_gateway_header_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


