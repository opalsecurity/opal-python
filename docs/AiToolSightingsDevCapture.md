# AiToolSightingsDevCapture

# AiToolSightingsDevCapture Object ### Description Dev only, sent while client settings say `dev_capture`: every host the browser opened, and the AI tools' own API requests and responses. Opal stores it only when it runs in dev or locally, and drops it everywhere else.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**hosts** | [**List[AiToolDevHost]**](AiToolDevHost.md) |  | [optional] 
**raw** | **List[Dict[str, object]]** | Captured API calls, each with at least &#x60;id&#x60;, &#x60;tool&#x60;, &#x60;day&#x60; and &#x60;at&#x60;, stored as sent. A capture whose &#x60;id&#x60; Opal already has is not stored again. | [optional] 

## Example

```python
from opal_security.models.ai_tool_sightings_dev_capture import AiToolSightingsDevCapture

# TODO update the JSON string below
json = "{}"
# create an instance of AiToolSightingsDevCapture from a JSON string
ai_tool_sightings_dev_capture_instance = AiToolSightingsDevCapture.from_json(json)
# print the JSON string representation of the object
print(AiToolSightingsDevCapture.to_json())

# convert the object into a dict
ai_tool_sightings_dev_capture_dict = ai_tool_sightings_dev_capture_instance.to_dict()
# create an instance of AiToolSightingsDevCapture from a dict
ai_tool_sightings_dev_capture_from_dict = AiToolSightingsDevCapture.from_dict(ai_tool_sightings_dev_capture_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


