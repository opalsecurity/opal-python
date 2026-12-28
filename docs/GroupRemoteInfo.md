# GroupRemoteInfo

Information that defines the remote group. This replaces the deprecated remote_id and metadata fields. If remote_info is provided, a group will be imported into Opal. For group types that support group creation through Opal, a new group will be created if remote_info is not provided.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**active_directory_group** | [**GroupRemoteInfoActiveDirectoryGroup**](GroupRemoteInfoActiveDirectoryGroup.md) |  | [optional] 
**tailscale_group** | [**GroupRemoteInfoTailscaleGroup**](GroupRemoteInfoTailscaleGroup.md) |  | [optional] 
**cursor_group** | [**GroupRemoteInfoCursorGroup**](GroupRemoteInfoCursorGroup.md) |  | [optional] 
**anthropic_rbac_group** | [**GroupRemoteInfoAnthropicRbacGroup**](GroupRemoteInfoAnthropicRbacGroup.md) |  | [optional] 
**twingate_group** | [**GroupRemoteInfoTwingateGroup**](GroupRemoteInfoTwingateGroup.md) |  | [optional] 
**twingate_group_synced** | [**GroupRemoteInfoTwingateGroupSynced**](GroupRemoteInfoTwingateGroupSynced.md) |  | [optional] 
**aws_sso_group** | [**GroupRemoteInfoAwsSsoGroup**](GroupRemoteInfoAwsSsoGroup.md) |  | [optional] 
**databricks_account_group** | [**GroupRemoteInfoDatabricksAccountGroup**](GroupRemoteInfoDatabricksAccountGroup.md) |  | [optional] 
**connector_group** | [**GroupRemoteInfoConnectorGroup**](GroupRemoteInfoConnectorGroup.md) |  | [optional] 
**github_team** | [**GroupRemoteInfoGithubTeam**](GroupRemoteInfoGithubTeam.md) |  | [optional] 
**github_enterprise_team** | [**GroupRemoteInfoGithubEnterpriseTeam**](GroupRemoteInfoGithubEnterpriseTeam.md) |  | [optional] 
**gitlab_group** | [**GroupRemoteInfoGitlabGroup**](GroupRemoteInfoGitlabGroup.md) |  | [optional] 
**google_group** | [**GroupRemoteInfoGoogleGroup**](GroupRemoteInfoGoogleGroup.md) |  | [optional] 
**ldap_group** | [**GroupRemoteInfoLdapGroup**](GroupRemoteInfoLdapGroup.md) |  | [optional] 
**okta_group** | [**GroupRemoteInfoOktaGroup**](GroupRemoteInfoOktaGroup.md) |  | [optional] 
**duo_group** | [**GroupRemoteInfoDuoGroup**](GroupRemoteInfoDuoGroup.md) |  | [optional] 
**azure_ad_security_group** | [**GroupRemoteInfoAzureAdSecurityGroup**](GroupRemoteInfoAzureAdSecurityGroup.md) |  | [optional] 
**azure_ad_microsoft_365_group** | [**GroupRemoteInfoAzureAdMicrosoft365Group**](GroupRemoteInfoAzureAdMicrosoft365Group.md) |  | [optional] 
**snowflake_role** | [**GroupRemoteInfoSnowflakeRole**](GroupRemoteInfoSnowflakeRole.md) |  | [optional] 
**okta_group_rule** | [**GroupRemoteInfoOktaGroupRule**](GroupRemoteInfoOktaGroupRule.md) |  | [optional] 
**workday_user_security_group** | [**GroupRemoteInfoWorkdayUserSecurityGroup**](GroupRemoteInfoWorkdayUserSecurityGroup.md) |  | [optional] 
**pagerduty_on_call_schedule** | [**GroupRemoteInfoPagerdutyOnCallSchedule**](GroupRemoteInfoPagerdutyOnCallSchedule.md) |  | [optional] 
**incidentio_on_call_schedule** | [**GroupRemoteInfoIncidentioOnCallSchedule**](GroupRemoteInfoIncidentioOnCallSchedule.md) |  | [optional] 
**rootly_on_call_schedule** | [**GroupRemoteInfoRootlyOnCallSchedule**](GroupRemoteInfoRootlyOnCallSchedule.md) |  | [optional] 
**rootly_team** | [**GroupRemoteInfoRootlyTeam**](GroupRemoteInfoRootlyTeam.md) |  | [optional] 
**datadog_on_call_schedule** | [**GroupRemoteInfoDatadogOnCallSchedule**](GroupRemoteInfoDatadogOnCallSchedule.md) |  | [optional] 
**devin_group** | [**GroupRemoteInfoDevinGroup**](GroupRemoteInfoDevinGroup.md) |  | [optional] 
**clickhouse_role** | [**GroupRemoteInfoClickhouseRole**](GroupRemoteInfoClickhouseRole.md) |  | [optional] 
**grafana_team** | [**GroupRemoteInfoGrafanaTeam**](GroupRemoteInfoGrafanaTeam.md) |  | [optional] 
**zendesk_group** | [**GroupRemoteInfoZendeskGroup**](GroupRemoteInfoZendeskGroup.md) |  | [optional] 
**slack_user_group** | [**GroupRemoteInfoSlackUserGroup**](GroupRemoteInfoSlackUserGroup.md) |  | [optional] 
**zendesk_organization** | [**GroupRemoteInfoZendeskOrganization**](GroupRemoteInfoZendeskOrganization.md) |  | [optional] 
**hubspot_team** | [**GroupRemoteInfoHubspotTeam**](GroupRemoteInfoHubspotTeam.md) |  | [optional] 
**tableau_group** | [**GroupRemoteInfoTableauGroup**](GroupRemoteInfoTableauGroup.md) |  | [optional] 
**confluence_group** | [**GroupRemoteInfoConfluenceGroup**](GroupRemoteInfoConfluenceGroup.md) |  | [optional] 
**jira_group** | [**GroupRemoteInfoJiraGroup**](GroupRemoteInfoJiraGroup.md) |  | [optional] 
**docusign_group** | [**GroupRemoteInfoDocusignGroup**](GroupRemoteInfoDocusignGroup.md) |  | [optional] 
**zoom_group** | [**GroupRemoteInfoZoomGroup**](GroupRemoteInfoZoomGroup.md) |  | [optional] 
**ramp_department** | [**GroupRemoteInfoRampDepartment**](GroupRemoteInfoRampDepartment.md) |  | [optional] 
**ramp_location** | [**GroupRemoteInfoRampLocation**](GroupRemoteInfoRampLocation.md) |  | [optional] 
**wrike_group** | [**GroupRemoteInfoWrikeGroup**](GroupRemoteInfoWrikeGroup.md) |  | [optional] 
**axiom_group** | [**GroupRemoteInfoAxiomGroup**](GroupRemoteInfoAxiomGroup.md) |  | [optional] 
**docusign_signing_group** | [**GroupRemoteInfoDocusignSigningGroup**](GroupRemoteInfoDocusignSigningGroup.md) |  | [optional] 
**linear_team** | [**GroupRemoteInfoLinearTeam**](GroupRemoteInfoLinearTeam.md) |  | [optional] 
**box_group** | [**GroupRemoteInfoBoxGroup**](GroupRemoteInfoBoxGroup.md) |  | [optional] 
**vault_identity_group** | [**GroupRemoteInfoVaultIdentityGroup**](GroupRemoteInfoVaultIdentityGroup.md) |  | [optional] 
**activecampaign_group** | [**GroupRemoteInfoActivecampaignGroup**](GroupRemoteInfoActivecampaignGroup.md) |  | [optional] 
**aha_team** | [**GroupRemoteInfoAhaTeam**](GroupRemoteInfoAhaTeam.md) |  | [optional] 
**asana_team** | [**GroupRemoteInfoAsanaTeam**](GroupRemoteInfoAsanaTeam.md) |  | [optional] 
**bitwarden_group** | [**GroupRemoteInfoBitwardenGroup**](GroupRemoteInfoBitwardenGroup.md) |  | [optional] 
**calendly_group** | [**GroupRemoteInfoCalendlyGroup**](GroupRemoteInfoCalendlyGroup.md) |  | [optional] 
**jenkins_group** | [**GroupRemoteInfoJenkinsGroup**](GroupRemoteInfoJenkinsGroup.md) |  | [optional] 
**miro_team** | [**GroupRemoteInfoMiroTeam**](GroupRemoteInfoMiroTeam.md) |  | [optional] 
**miro_user_group** | [**GroupRemoteInfoMiroUserGroup**](GroupRemoteInfoMiroUserGroup.md) |  | [optional] 
**onelogin_role** | [**GroupRemoteInfoOneloginRole**](GroupRemoteInfoOneloginRole.md) |  | [optional] 
**onelogin_group** | [**GroupRemoteInfoOneloginGroup**](GroupRemoteInfoOneloginGroup.md) |  | [optional] 
**square_location** | [**GroupRemoteInfoSquareLocation**](GroupRemoteInfoSquareLocation.md) |  | [optional] 
**square_job** | [**GroupRemoteInfoSquareJob**](GroupRemoteInfoSquareJob.md) |  | [optional] 
**rippling_department** | [**GroupRemoteInfoRipplingDepartment**](GroupRemoteInfoRipplingDepartment.md) |  | [optional] 
**rippling_team** | [**GroupRemoteInfoRipplingTeam**](GroupRemoteInfoRipplingTeam.md) |  | [optional] 
**rippling_supergroup** | [**GroupRemoteInfoRipplingSupergroup**](GroupRemoteInfoRipplingSupergroup.md) |  | [optional] 

## Example

```python
from opal_security.models.group_remote_info import GroupRemoteInfo

# TODO update the JSON string below
json = "{}"
# create an instance of GroupRemoteInfo from a JSON string
group_remote_info_instance = GroupRemoteInfo.from_json(json)
# print the JSON string representation of the object
print(GroupRemoteInfo.to_json())

# convert the object into a dict
group_remote_info_dict = group_remote_info_instance.to_dict()
# create an instance of GroupRemoteInfo from a dict
group_remote_info_from_dict = GroupRemoteInfo.from_dict(group_remote_info_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


