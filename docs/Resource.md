# Resource

# Resource Object ### Description The `Resource` object is used to represent a resource.  ### Usage Example Update from the `UPDATE Resources` endpoint.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**resource_id** | **UUID** | The ID of the resource. | 
**app_id** | **UUID** | The ID of the app. | [optional] 
**name** | **str** | The name of the resource. | [optional] 
**description** | **str** | A description of the resource. | [optional] 
**admin_owner_id** | **UUID** | The ID of the owner of the resource. | [optional] 
**remote_resource_id** | **str** | The ID of the resource on the remote system. | [optional] 
**remote_resource_name** | **str** | The name of the resource on the remote system. | [optional] 
**resource_type** | [**ResourceTypeEnum**](ResourceTypeEnum.md) |  | [optional] 
**max_duration** | **int** | The maximum duration for which the resource can be requested (in minutes). | [optional] 
**recommended_duration** | **int** | The recommended duration for which the resource should be requested (in minutes). -1 represents an indefinite duration. | [optional] 
**extensions_duration_in_minutes** | **int** | The duration for which access can be extended (in minutes). Set to 0 to disable extensions. When &gt; 0, extensions are enabled for the specified duration. | [optional] 
**require_manager_approval** | **bool** | A bool representing whether or not access requests to the resource require manager approval. | [optional] 
**require_support_ticket** | **bool** | A bool representing whether or not access requests to the resource require an access ticket. | [optional] 
**require_mfa_to_approve** | **bool** | A bool representing whether or not to require MFA for reviewers to approve requests for this resource. | [optional] 
**requires_forfeit_reason** | **bool** | A bool representing whether or not a reason is required when forfeiting access to this resource. | [optional] 
**require_mfa_to_request** | **bool** | A bool representing whether or not to require MFA for requesting access to this resource. | [optional] 
**require_mfa_to_connect** | **bool** | A bool representing whether or not to require MFA to connect to this resource. | [optional] 
**auto_approval** | **bool** | A bool representing whether or not to automatically approve requests to this resource. | [optional] 
**request_template_id** | **UUID** | The ID of the associated request template. | [optional] 
**is_requestable** | **bool** | A bool representing whether or not to allow access requests to this resource. Deprecated in favor of &#x60;request_configurations&#x60;. | [optional] 
**parent_resource_id** | **UUID** | The ID of the parent resource. | [optional] 
**configuration_template_id** | **UUID** | The ID of the associated configuration template. | [optional] 
**request_configurations** | [**List[RequestConfiguration]**](RequestConfiguration.md) | A list of configurations for requests to this resource. | [optional] 
**request_configuration_list** | [**List[RequestConfiguration]**](RequestConfiguration.md) | A list of configurations for requests to this resource. Deprecated in favor of &#x60;request_configurations&#x60;. | [optional] 
**ticket_propagation** | [**TicketPropagationConfiguration**](TicketPropagationConfiguration.md) |  | [optional] 
**custom_request_notification** | **str** | Custom request notification sent upon request approval. | [optional] 
**max_direct_users_allowed** | **int** | The maximum number of direct users allowed for this resource at once. Set to null to remove the limit. | [optional] 
**max_users_exceeded_message** | **str** | Custom message shown to users when the maximum number of allowed users for this resource has been reached. | [optional] 
**risk_sensitivity** | [**RiskSensitivityEnum**](RiskSensitivityEnum.md) | The risk sensitivity level for the resource. When an override is set, this field will match that. | [optional] [readonly] 
**risk_sensitivity_override** | [**RiskSensitivityEnum**](RiskSensitivityEnum.md) |  | [optional] 
**metadata** | **str** | JSON metadata about the remote resource. Only set for items linked to remote systems. See [this guide](https://docs.opal.dev/reference/end-system-objects) for details. | [optional] 
**remote_info** | [**ResourceRemoteInfo**](ResourceRemoteInfo.md) |  | [optional] 
**ancestor_resource_ids** | **List[UUID]** | List of resource IDs that are ancestors of this resource. | [optional] 
**descendant_resource_ids** | **List[UUID]** | List of resource IDs that are descendants of this resource. | [optional] 
**match_remote_name** | **bool** | A bool representing whether or not the resource&#39;s name is synced from the end system. When true, the name is overwritten with the remote name on each sync. Defaults to false. | [optional] 
**match_remote_description** | **bool** | A bool representing whether or not the resource&#39;s description is synced from the end system. When true, the description is overwritten with the remote description on each sync. Defaults to false. | [optional] 
**last_successful_sync** | [**SyncTask**](SyncTask.md) | Information about the last successful sync of this resource. | [optional] [readonly] 
**custom_attributes** | [**List[CustomAttribute]**](CustomAttribute.md) | The custom attributes set on this resource. | [optional] 

## Example

```python
from opal_security.models.resource import Resource

# TODO update the JSON string below
json = "{}"
# create an instance of Resource from a JSON string
resource_instance = Resource.from_json(json)
# print the JSON string representation of the object
print(Resource.to_json())

# convert the object into a dict
resource_dict = resource_instance.to_dict()
# create an instance of Resource from a dict
resource_from_dict = Resource.from_dict(resource_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


