# AiToolDevHost

# AiToolDevHost Object ### Description A host the browser opened on a day, AI tool or not.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**host** | **str** |  | 
**day** | **str** |  | 
**first_seen** | **datetime** |  | 
**last_seen** | **datetime** |  | 
**visits** | **int** |  | 

## Example

```python
from opal_security.models.ai_tool_dev_host import AiToolDevHost

# TODO update the JSON string below
json = "{}"
# create an instance of AiToolDevHost from a JSON string
ai_tool_dev_host_instance = AiToolDevHost.from_json(json)
# print the JSON string representation of the object
print(AiToolDevHost.to_json())

# convert the object into a dict
ai_tool_dev_host_dict = ai_tool_dev_host_instance.to_dict()
# create an instance of AiToolDevHost from a dict
ai_tool_dev_host_from_dict = AiToolDevHost.from_dict(ai_tool_dev_host_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


