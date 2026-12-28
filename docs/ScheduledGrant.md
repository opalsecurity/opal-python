# ScheduledGrant

Approved access waiting for its start time. The recipient has no access until `start_at`.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **UUID** | The ID of the scheduled grant. | 
**status** | [**ScheduledGrantStatusEnum**](ScheduledGrantStatusEnum.md) |  | 
**start_at** | **datetime** | When access is scheduled to begin. | 
**expiration** | **datetime** | When the granted access expires. Null if it does not expire or if &#x60;duration_minutes&#x60; sets it. | [optional] 
**duration_minutes** | **int** | How long access lasts after &#x60;start_at&#x60;. Null if the access does not expire. | [optional] 
**principal_id** | **UUID** | The ID of the user or group that will receive access. | [optional] 
**principal_type** | [**EntityTypeEnum**](EntityTypeEnum.md) |  | [optional] 
**entity_id** | **UUID** | The ID of the resource or group the access is for. | [optional] 
**entity_type** | [**EntityTypeEnum**](EntityTypeEnum.md) |  | [optional] 
**access_level_remote_id** | **str** | The remote ID of the access level being granted. | [optional] 
**request_id** | **UUID** | The access request this grant was created from. Null for grants an admin added directly. | [optional] 
**created_by_user_id** | **UUID** | The requester for grants created from a request, or the admin who added the grant. | [optional] 
**failed_at** | **datetime** | When provisioning permanently failed. Null unless &#x60;status&#x60; is FAILED. | [optional] 
**failed_reason** | **str** | Why provisioning permanently failed. Null unless &#x60;status&#x60; is FAILED. | [optional] 

## Example

```python
from opal_security.models.scheduled_grant import ScheduledGrant

# TODO update the JSON string below
json = "{}"
# create an instance of ScheduledGrant from a JSON string
scheduled_grant_instance = ScheduledGrant.from_json(json)
# print the JSON string representation of the object
print(ScheduledGrant.to_json())

# convert the object into a dict
scheduled_grant_dict = scheduled_grant_instance.to_dict()
# create an instance of ScheduledGrant from a dict
scheduled_grant_from_dict = ScheduledGrant.from_dict(scheduled_grant_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


