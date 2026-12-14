# UpdateLlmSettingsInfo

Information needed to update org LLM settings.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**provider** | [**LlmProvider**](LlmProvider.md) |  | 
**bedrock_region** | **str** | AWS region used when &#x60;provider&#x60; is &#x60;BEDROCK&#x60;. Omit or send an empty string to clear. A non-empty value with any other provider is rejected. | [optional] 

## Example

```python
from opal_security.models.update_llm_settings_info import UpdateLlmSettingsInfo

# TODO update the JSON string below
json = "{}"
# create an instance of UpdateLlmSettingsInfo from a JSON string
update_llm_settings_info_instance = UpdateLlmSettingsInfo.from_json(json)
# print the JSON string representation of the object
print(UpdateLlmSettingsInfo.to_json())

# convert the object into a dict
update_llm_settings_info_dict = update_llm_settings_info_instance.to_dict()
# create an instance of UpdateLlmSettingsInfo from a dict
update_llm_settings_info_from_dict = UpdateLlmSettingsInfo.from_dict(update_llm_settings_info_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


