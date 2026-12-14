# AiToolSightingsReport

# AiToolSightingsReport Object ### Description AI tools one person was seen using in a browser, at most 200 sightings per report.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**sightings** | [**List[AiToolSighting]**](AiToolSighting.md) |  | 
**dev_capture** | [**AiToolSightingsDevCapture**](AiToolSightingsDevCapture.md) |  | [optional] 

## Example

```python
from opal_security.models.ai_tool_sightings_report import AiToolSightingsReport

# TODO update the JSON string below
json = "{}"
# create an instance of AiToolSightingsReport from a JSON string
ai_tool_sightings_report_instance = AiToolSightingsReport.from_json(json)
# print the JSON string representation of the object
print(AiToolSightingsReport.to_json())

# convert the object into a dict
ai_tool_sightings_report_dict = ai_tool_sightings_report_instance.to_dict()
# create an instance of AiToolSightingsReport from a dict
ai_tool_sightings_report_from_dict = AiToolSightingsReport.from_dict(ai_tool_sightings_report_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


