# UpdateScheduledGrantInfo

When a scheduled grant starts and how long its access lasts.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**start_at** | **datetime** | When access should begin. Must be in the future. | 
**duration_minutes** | **int** | How long access lasts after &#x60;start_at&#x60;. Omit (or send &#x60;0&#x60;) for access that does not expire. | [optional] 

## Example

```python
from opal_security.models.update_scheduled_grant_info import UpdateScheduledGrantInfo

# TODO update the JSON string below
json = "{}"
# create an instance of UpdateScheduledGrantInfo from a JSON string
update_scheduled_grant_info_instance = UpdateScheduledGrantInfo.from_json(json)
# print the JSON string representation of the object
print(UpdateScheduledGrantInfo.to_json())

# convert the object into a dict
update_scheduled_grant_info_dict = update_scheduled_grant_info_instance.to_dict()
# create an instance of UpdateScheduledGrantInfo from a dict
update_scheduled_grant_info_from_dict = UpdateScheduledGrantInfo.from_dict(update_scheduled_grant_info_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


