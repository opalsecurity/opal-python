# AiToolSightingsResult

# AiToolSightingsResult Object ### Description What one sightings report did.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**received** | **int** | Sightings in the report. | 
**recorded** | **int** | Sightings stored. Lower than &#x60;received&#x60; when a sighting named a tool that is not in the catalog, a host that is not the tool&#39;s, or a day that could not be read, or when shadow AI detection is off. | 

## Example

```python
from opal_security.models.ai_tool_sightings_result import AiToolSightingsResult

# TODO update the JSON string below
json = "{}"
# create an instance of AiToolSightingsResult from a JSON string
ai_tool_sightings_result_instance = AiToolSightingsResult.from_json(json)
# print the JSON string representation of the object
print(AiToolSightingsResult.to_json())

# convert the object into a dict
ai_tool_sightings_result_dict = ai_tool_sightings_result_instance.to_dict()
# create an instance of AiToolSightingsResult from a dict
ai_tool_sightings_result_from_dict = AiToolSightingsResult.from_dict(ai_tool_sightings_result_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


