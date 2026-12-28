# CampaignItem

A campaign review item — one access under review, matching a row on the admin Reviews tab: a direct grant (ROLE_ASSIGNMENT) or a principal's effective access as of the campaign's snapshot (EFFECTIVE_ACCESS). EFFECTIVE_ACCESS is not generally available yet. 

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**campaign_item_id** | **UUID** | The ID of the campaign item. | 
**campaign_id** | **UUID** | The ID of the parent campaign. | 
**target_type** | [**CampaignItemTargetTypeEnum**](CampaignItemTargetTypeEnum.md) |  | 
**role_assignment_id** | **UUID** | The item&#39;s &#x60;target_id&#x60;: the role assignment ID when &#x60;target_type&#x60; is ROLE_ASSIGNMENT, the effective access snapshot ID when it is EFFECTIVE_ACCESS.  | 
**effective_access** | [**EffectiveAccess**](EffectiveAccess.md) | The snapshotted access an EFFECTIVE_ACCESS item reviews, with every path as of the snapshot. Null for other target types.  | [optional] 
**needs_remediation** | **bool** | True when a revoke on this item leaves the access in place: the decision is a revoke and the snapshot has a path the revoke push cannot remove (a group, an inherited or an end-system path). The access is still in place until that path is remediated. Always false for a ROLE_ASSIGNMENT item and for every item of a campaign whose revoke_on is NONE, which pushes no revoke.  | 
**status** | [**CampaignItemStatusEnum**](CampaignItemStatusEnum.md) |  | 
**created_at** | **datetime** | When the item was created (snapshotted into the campaign). | 
**is_target_deleted** | **bool** | True when the item&#39;s direct grant is soft-deleted. | 
**principal_id** | **UUID** | Principal ID of the reviewed access. Null if the target is missing. | [optional] 
**principal_type** | [**EntityTypeEnum**](EntityTypeEnum.md) | Principal entity type on the role assignment (USER, GROUP, or RESOURCE). Null if the RA is missing. Distinct from &#x60;principal_user_kind&#x60;, which further classifies USER principals.  | [optional] 
**principal_user_kind** | [**CampaignItemPrincipalUserKindEnum**](CampaignItemPrincipalUserKindEnum.md) | When &#x60;principal_type&#x60; is USER, further classifies the identity for access-review analytics: HUMAN (regular user), SERVICE_ACCOUNT, or AGENTIC (rows in service_user_configurations). Null when &#x60;principal_type&#x60; is not USER or the role assignment is missing.  | [optional] 
**principal_name** | **str** | Denormalized display name of the principal: user full name, group name, or resource name. Null when the principal row cannot be loaded or the role assignment is missing.  | [optional] 
**principal_email** | **str** | Denormalized email of the principal when &#x60;principal_type&#x60; is USER. Null for non-USER principals, missing RAs, or when the user row cannot be loaded.  | [optional] 
**entity_id** | **UUID** | Entitlement entity ID. Null if the RA is missing. | [optional] 
**entity_type** | [**EntityTypeEnum**](EntityTypeEnum.md) | Entitlement entity type. Null if the RA is missing. | [optional] 
**entity_name** | **str** | Denormalized display name of the entitlement entity (resource or group). Null when the entity row cannot be loaded or the role assignment is missing.  | [optional] 
**access_level** | [**ResourceAccessLevel**](ResourceAccessLevel.md) | Access level on the role assignment, if any. | [optional] 
**access_level_name** | **str** | Denormalized access level name stored on the campaign item. | [optional] 
**reviews** | [**List[CampaignItemReview]**](CampaignItemReview.md) | Reviewer assignments and decisions for this item. | 
**admin_override** | [**CampaignItemAdminOverride**](CampaignItemAdminOverride.md) | Admin override, if any. | [optional] 

## Example

```python
from opal_security.models.campaign_item import CampaignItem

# TODO update the JSON string below
json = "{}"
# create an instance of CampaignItem from a JSON string
campaign_item_instance = CampaignItem.from_json(json)
# print the JSON string representation of the object
print(CampaignItem.to_json())

# convert the object into a dict
campaign_item_dict = campaign_item_instance.to_dict()
# create an instance of CampaignItem from a dict
campaign_item_from_dict = CampaignItem.from_dict(campaign_item_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


