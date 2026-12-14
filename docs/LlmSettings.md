# LlmSettings

Org-level AI Features LLM provider selection.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**provider** | [**LlmProvider**](LlmProvider.md) |  | 
**bedrock_region** | **str** | AWS region used when &#x60;provider&#x60; is &#x60;BEDROCK&#x60;. Omitted when not set. | [optional] 

## Example

```python
from opal_security.models.llm_settings import LlmSettings

# TODO update the JSON string below
json = "{}"
# create an instance of LlmSettings from a JSON string
llm_settings_instance = LlmSettings.from_json(json)
# print the JSON string representation of the object
print(LlmSettings.to_json())

# convert the object into a dict
llm_settings_dict = llm_settings_instance.to_dict()
# create an instance of LlmSettings from a dict
llm_settings_from_dict = LlmSettings.from_dict(llm_settings_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


