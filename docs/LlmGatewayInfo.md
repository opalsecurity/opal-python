# LlmGatewayInfo

Non-secret AI gateway settings returned by the API.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**base_url** | **str** | The gateway&#39;s Anthropic-compatible base URL (without &#x60;/v1/messages&#x60;). | 
**header_names** | **List[str]** | Names of extra headers configured on the gateway. Header values are write-only and never returned. | [optional] 

## Example

```python
from opal_security.models.llm_gateway_info import LlmGatewayInfo

# TODO update the JSON string below
json = "{}"
# create an instance of LlmGatewayInfo from a JSON string
llm_gateway_info_instance = LlmGatewayInfo.from_json(json)
# print the JSON string representation of the object
print(LlmGatewayInfo.to_json())

# convert the object into a dict
llm_gateway_info_dict = llm_gateway_info_instance.to_dict()
# create an instance of LlmGatewayInfo from a dict
llm_gateway_info_from_dict = LlmGatewayInfo.from_dict(llm_gateway_info_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


