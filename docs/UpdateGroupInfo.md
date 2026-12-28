# UpdateGroupInfo

# UpdateGroupInfo Object ### Description The `UpdateGroupInfo` object is used as an input to the UpdateGroup API.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**group_id** | **UUID** | The ID of the group. | 
**name** | **str** | The name of the group. | [optional] 
**description** | **str** | A description of the group. | [optional] 
**admin_owner_id** | **UUID** | The ID of the owner of the group. | [optional] 
**max_duration** | **int** | The maximum duration for which the group can be requested (in minutes). Use -1 to set to indefinite. Deprecated in favor of &#x60;request_configurations&#x60;. | [optional] 
**recommended_duration** | **int** | The recommended duration for which the group should be requested (in minutes). Will be the default value in a request. Use -1 to set to indefinite and 0 to unset. Deprecated in favor of &#x60;request_configurations&#x60;. | [optional] 
**require_manager_approval** | **bool** | A bool representing whether or not access requests to the group require manager approval. Deprecated in favor of &#x60;request_configurations&#x60;. | [optional] 
**require_support_ticket** | **bool** | A bool representing whether or not access requests to the group require an access ticket. Deprecated in favor of &#x60;request_configurations&#x60;. | [optional] 
**folder_id** | **UUID** | The ID of the folder that the group is located in. | [optional] 
**require_mfa_to_approve** | **bool** | A bool representing whether or not to require MFA for reviewers to approve requests for this group. | [optional] 
**requires_forfeit_reason** | **bool** | A bool representing whether or not a reason is required when forfeiting access to this group. | [optional] 
**require_mfa_to_request** | **bool** | A bool representing whether or not to require MFA for requesting access to this group. Deprecated in favor of &#x60;request_configurations&#x60;. | [optional] 
**auto_approval** | **bool** | A bool representing whether or not to automatically approve requests to this group. Deprecated in favor of &#x60;request_configurations&#x60;. | [optional] 
**configuration_template_id** | **UUID** | Deprecated. Use &#x60;PUT /groups/{group_id}/configuration-template&#x60; instead; that endpoint exposes attach, re-point, and detach as a single idempotent REST sub-resource and is the Terraform-friendly surface for managing this linkage. This field remains honored on the main PUT for now: set to a UUID to attach or re-point, set to &#x60;null&#x60; to unlink (forks the template into a private configuration that preserves the current settings), omit to leave linkage unchanged. Scheduled for removal in a future major version. | [optional] 
**request_template_id** | **UUID** | The ID of the associated request template. Deprecated in favor of &#x60;request_configurations&#x60;. | [optional] 
**is_requestable** | **bool** | A bool representing whether or not to allow access requests to this group. Deprecated in favor of &#x60;request_configurations&#x60;. | [optional] 
**group_leader_user_ids** | **List[UUID]** | A list of User IDs for the group leaders of the group | [optional] 
**extensions_duration_in_minutes** | **int** | The duration for which access can be extended (in minutes). Deprecated, set the extension duration in the request_configuration you want it to apply to. | [optional] 
**request_configurations** | [**List[RequestConfiguration]**](RequestConfiguration.md) | The request configuration list of the configuration template. If not provided, the default request configuration will be used. | [optional] 
**request_configuration_list** | [**CreateRequestConfigurationInfoList**](CreateRequestConfigurationInfoList.md) | The request configuration list of the configuration template. If not provided, the default request configuration will be used. Deprecated in favor of &#x60;request_configurations&#x60;. | [optional] 
**custom_request_notification** | **str** | Custom request notification sent to the requester when the request is approved. | [optional] 
**max_direct_users_allowed** | **int** | The maximum number of direct users allowed for this group at once. Set to null to remove the limit. | [optional] 
**max_users_exceeded_message** | **str** | Custom message shown to users when the maximum number of allowed users for this group has been reached. Set to null to clear. | [optional] 
**risk_sensitivity_override** | [**RiskSensitivityEnum**](RiskSensitivityEnum.md) |  | [optional] 
**match_remote_name** | **bool** | A bool representing whether or not the group&#39;s name should be synced from the end system. When true, the name is overwritten with the remote name on each sync, so a &#x60;name&#x60; provided together with this field set to true will be replaced at the next sync. If not provided, the current value is left unchanged. | [optional] 
**match_remote_description** | **bool** | A bool representing whether or not the group&#39;s description should be synced from the end system. When true, the description is overwritten with the remote description on each sync, so a &#x60;description&#x60; provided together with this field set to true will be replaced at the next sync. If not provided, the current value is left unchanged. | [optional] 

## Example

```python
from opal_security.models.update_group_info import UpdateGroupInfo

# TODO update the JSON string below
json = "{}"
# create an instance of UpdateGroupInfo from a JSON string
update_group_info_instance = UpdateGroupInfo.from_json(json)
# print the JSON string representation of the object
print(UpdateGroupInfo.to_json())

# convert the object into a dict
update_group_info_dict = update_group_info_instance.to_dict()
# create an instance of UpdateGroupInfo from a dict
update_group_info_from_dict = UpdateGroupInfo.from_dict(update_group_info_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


