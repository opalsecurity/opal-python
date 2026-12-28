# LlmIntegrationList

A list of LLM integrations.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**results** | [**List[LlmIntegration]**](LlmIntegration.md) |  | 

## Example

```python
from opal_security.models.llm_integration_list import LlmIntegrationList

# TODO update the JSON string below
json = "{}"
# create an instance of LlmIntegrationList from a JSON string
llm_integration_list_instance = LlmIntegrationList.from_json(json)
# print the JSON string representation of the object
print(LlmIntegrationList.to_json())

# convert the object into a dict
llm_integration_list_dict = llm_integration_list_instance.to_dict()
# create an instance of LlmIntegrationList from a dict
llm_integration_list_from_dict = LlmIntegrationList.from_dict(llm_integration_list_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


