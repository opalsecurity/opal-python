# ResourceRemoteInfo

Information that defines the remote resource. This replaces the deprecated remote_id and metadata fields.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**databricks_account_service_principal** | [**ResourceRemoteInfoDatabricksAccountServicePrincipal**](ResourceRemoteInfoDatabricksAccountServicePrincipal.md) |  | [optional] 
**azure_subscription** | [**ResourceRemoteInfoAzureSubscription**](ResourceRemoteInfoAzureSubscription.md) |  | [optional] 
**azure_resource_group** | [**ResourceRemoteInfoAzureResourceGroup**](ResourceRemoteInfoAzureResourceGroup.md) |  | [optional] 
**azure_management_group** | [**ResourceRemoteInfoAzureManagementGroup**](ResourceRemoteInfoAzureManagementGroup.md) |  | [optional] 
**azure_virtual_machine** | [**ResourceRemoteInfoAzureVirtualMachine**](ResourceRemoteInfoAzureVirtualMachine.md) |  | [optional] 
**azure_storage_account** | [**ResourceRemoteInfoAzureStorageAccount**](ResourceRemoteInfoAzureStorageAccount.md) |  | [optional] 
**azure_storage_container** | [**ResourceRemoteInfoAzureStorageContainer**](ResourceRemoteInfoAzureStorageContainer.md) |  | [optional] 
**azure_sql_server** | [**ResourceRemoteInfoAzureSqlServer**](ResourceRemoteInfoAzureSqlServer.md) |  | [optional] 
**azure_sql_database** | [**ResourceRemoteInfoAzureSqlDatabase**](ResourceRemoteInfoAzureSqlDatabase.md) |  | [optional] 
**azure_sql_managed_instance** | [**ResourceRemoteInfoAzureSqlManagedInstance**](ResourceRemoteInfoAzureSqlManagedInstance.md) |  | [optional] 
**azure_sql_managed_database** | [**ResourceRemoteInfoAzureSqlManagedDatabase**](ResourceRemoteInfoAzureSqlManagedDatabase.md) |  | [optional] 
**azure_user_assigned_managed_identity** | [**ResourceRemoteInfoAzureUserAssignedManagedIdentity**](ResourceRemoteInfoAzureUserAssignedManagedIdentity.md) |  | [optional] 
**azure_enterprise_app** | [**ResourceRemoteInfoAzureEnterpriseApp**](ResourceRemoteInfoAzureEnterpriseApp.md) |  | [optional] 
**azure_entra_id_role** | [**ResourceRemoteInfoAzureEntraIdRole**](ResourceRemoteInfoAzureEntraIdRole.md) |  | [optional] 
**aws_organizational_unit** | [**ResourceRemoteInfoAwsOrganizationalUnit**](ResourceRemoteInfoAwsOrganizationalUnit.md) |  | [optional] 
**aws_account** | [**ResourceRemoteInfoAwsAccount**](ResourceRemoteInfoAwsAccount.md) |  | [optional] 
**aws_permission_set** | [**ResourceRemoteInfoAwsPermissionSet**](ResourceRemoteInfoAwsPermissionSet.md) |  | [optional] 
**aws_iam_role** | [**ResourceRemoteInfoAwsIamRole**](ResourceRemoteInfoAwsIamRole.md) |  | [optional] 
**aws_ec2_instance** | [**ResourceRemoteInfoAwsEc2Instance**](ResourceRemoteInfoAwsEc2Instance.md) |  | [optional] 
**aws_rds_cluster** | [**ResourceRemoteInfoAwsRdsCluster**](ResourceRemoteInfoAwsRdsCluster.md) |  | [optional] 
**aws_rds_instance** | [**ResourceRemoteInfoAwsRdsInstance**](ResourceRemoteInfoAwsRdsInstance.md) |  | [optional] 
**aws_eks_cluster** | [**ResourceRemoteInfoAwsEksCluster**](ResourceRemoteInfoAwsEksCluster.md) |  | [optional] 
**custom_connector** | [**ResourceRemoteInfoCustomConnector**](ResourceRemoteInfoCustomConnector.md) |  | [optional] 
**gcp_organization** | [**ResourceRemoteInfoGcpOrganization**](ResourceRemoteInfoGcpOrganization.md) |  | [optional] 
**gcp_bucket** | [**ResourceRemoteInfoGcpBucket**](ResourceRemoteInfoGcpBucket.md) |  | [optional] 
**gcp_compute_instance** | [**ResourceRemoteInfoGcpComputeInstance**](ResourceRemoteInfoGcpComputeInstance.md) |  | [optional] 
**gcp_big_query_dataset** | [**ResourceRemoteInfoGcpBigQueryDataset**](ResourceRemoteInfoGcpBigQueryDataset.md) |  | [optional] 
**gcp_big_query_table** | [**ResourceRemoteInfoGcpBigQueryTable**](ResourceRemoteInfoGcpBigQueryTable.md) |  | [optional] 
**gcp_folder** | [**ResourceRemoteInfoGcpFolder**](ResourceRemoteInfoGcpFolder.md) |  | [optional] 
**gcp_gke_cluster** | [**ResourceRemoteInfoGcpGkeCluster**](ResourceRemoteInfoGcpGkeCluster.md) |  | [optional] 
**gcp_project** | [**ResourceRemoteInfoGcpProject**](ResourceRemoteInfoGcpProject.md) |  | [optional] 
**gcp_sql_instance** | [**ResourceRemoteInfoGcpSqlInstance**](ResourceRemoteInfoGcpSqlInstance.md) |  | [optional] 
**gcp_billing_account** | [**ResourceRemoteInfoGcpBillingAccount**](ResourceRemoteInfoGcpBillingAccount.md) |  | [optional] 
**gcp_service_account** | [**ResourceRemoteInfoGcpServiceAccount**](ResourceRemoteInfoGcpServiceAccount.md) |  | [optional] 
**google_workspace_role** | [**ResourceRemoteInfoGoogleWorkspaceRole**](ResourceRemoteInfoGoogleWorkspaceRole.md) |  | [optional] 
**github_repo** | [**ResourceRemoteInfoGithubRepo**](ResourceRemoteInfoGithubRepo.md) |  | [optional] 
**github_org_role** | [**ResourceRemoteInfoGithubOrgRole**](ResourceRemoteInfoGithubOrgRole.md) |  | [optional] 
**github_org** | [**ResourceRemoteInfoGithubOrg**](ResourceRemoteInfoGithubOrg.md) |  | [optional] 
**github_enterprise_role** | [**ResourceRemoteInfoGithubEnterpriseRole**](ResourceRemoteInfoGithubEnterpriseRole.md) |  | [optional] 
**gitlab_project** | [**ResourceRemoteInfoGitlabProject**](ResourceRemoteInfoGitlabProject.md) |  | [optional] 
**okta_app** | [**ResourceRemoteInfoOktaApp**](ResourceRemoteInfoOktaApp.md) |  | [optional] 
**okta_standard_role** | [**ResourceRemoteInfoOktaStandardRole**](ResourceRemoteInfoOktaStandardRole.md) |  | [optional] 
**okta_custom_role** | [**ResourceRemoteInfoOktaCustomRole**](ResourceRemoteInfoOktaCustomRole.md) |  | [optional] 
**snowflake_database** | [**ResourceRemoteInfoSnowflakeDatabase**](ResourceRemoteInfoSnowflakeDatabase.md) |  | [optional] 
**snowflake_schema** | [**ResourceRemoteInfoSnowflakeSchema**](ResourceRemoteInfoSnowflakeSchema.md) |  | [optional] 
**snowflake_table** | [**ResourceRemoteInfoSnowflakeTable**](ResourceRemoteInfoSnowflakeTable.md) |  | [optional] 
**ilevel_advanced_role** | [**ResourceRemoteInfoIlevelAdvancedRole**](ResourceRemoteInfoIlevelAdvancedRole.md) |  | [optional] 
**tailscale_role** | [**ResourceRemoteInfoTailscaleRole**](ResourceRemoteInfoTailscaleRole.md) |  | [optional] 
**tailscale_ssh** | [**ResourceRemoteInfoTailscaleSsh**](ResourceRemoteInfoTailscaleSsh.md) |  | [optional] 
**twingate_resource** | [**ResourceRemoteInfoTwingateResource**](ResourceRemoteInfoTwingateResource.md) |  | [optional] 
**pagerduty_role** | [**ResourceRemoteInfoPagerdutyRole**](ResourceRemoteInfoPagerdutyRole.md) |  | [optional] 
**workday_role** | [**ResourceRemoteInfoWorkdayRole**](ResourceRemoteInfoWorkdayRole.md) |  | [optional] 
**salesforce_permission_set** | [**ResourceRemoteInfoSalesforcePermissionSet**](ResourceRemoteInfoSalesforcePermissionSet.md) |  | [optional] 
**salesforce_profile** | [**ResourceRemoteInfoSalesforceProfile**](ResourceRemoteInfoSalesforceProfile.md) |  | [optional] 
**docusign_permission_profile** | [**ResourceRemoteInfoDocusignPermissionProfile**](ResourceRemoteInfoDocusignPermissionProfile.md) |  | [optional] 
**salesforce_role** | [**ResourceRemoteInfoSalesforceRole**](ResourceRemoteInfoSalesforceRole.md) |  | [optional] 
**teleport_role** | [**ResourceRemoteInfoTeleportRole**](ResourceRemoteInfoTeleportRole.md) |  | [optional] 
**datastax_astra_role** | [**ResourceRemoteInfoDatastaxAstraRole**](ResourceRemoteInfoDatastaxAstraRole.md) |  | [optional] 
**coupa_role** | [**ResourceRemoteInfoCoupaRole**](ResourceRemoteInfoCoupaRole.md) |  | [optional] 
**cursor_organization** | [**ResourceRemoteInfoCursorOrganization**](ResourceRemoteInfoCursorOrganization.md) |  | [optional] 
**cursor_origin_repository** | [**ResourceRemoteInfoCursorOriginRepository**](ResourceRemoteInfoCursorOriginRepository.md) |  | [optional] 
**openai_platform_project** | [**ResourceRemoteInfoOpenaiPlatformProject**](ResourceRemoteInfoOpenaiPlatformProject.md) |  | [optional] 
**openai_platform_service_account** | [**ResourceRemoteInfoOpenaiPlatformServiceAccount**](ResourceRemoteInfoOpenaiPlatformServiceAccount.md) |  | [optional] 
**anthropic_workspace** | [**ResourceRemoteInfoAnthropicWorkspace**](ResourceRemoteInfoAnthropicWorkspace.md) |  | [optional] 
**anthropic_rbac_role** | [**ResourceRemoteInfoAnthropicRbacRole**](ResourceRemoteInfoAnthropicRbacRole.md) |  | [optional] 
**slack_organization** | [**ResourceRemoteInfoSlackOrganization**](ResourceRemoteInfoSlackOrganization.md) |  | [optional] 
**oracle_fusion_role** | [**ResourceRemoteInfoOracleFusionRole**](ResourceRemoteInfoOracleFusionRole.md) |  | [optional] 
**devin_organization** | [**ResourceRemoteInfoDevinOrganization**](ResourceRemoteInfoDevinOrganization.md) |  | [optional] 
**devin_role** | [**ResourceRemoteInfoDevinRole**](ResourceRemoteInfoDevinRole.md) |  | [optional] 
**netsuite_role** | [**ResourceRemoteInfoNetsuiteRole**](ResourceRemoteInfoNetsuiteRole.md) |  | [optional] 
**datadog_role** | [**ResourceRemoteInfoDatadogRole**](ResourceRemoteInfoDatadogRole.md) |  | [optional] 
**clickhouse_database** | [**ResourceRemoteInfoClickhouseDatabase**](ResourceRemoteInfoClickhouseDatabase.md) |  | [optional] 
**clickhouse_console_role** | [**ResourceRemoteInfoClickhouseConsoleRole**](ResourceRemoteInfoClickhouseConsoleRole.md) |  | [optional] 
**clickhouse_table** | [**ResourceRemoteInfoClickhouseTable**](ResourceRemoteInfoClickhouseTable.md) |  | [optional] 
**grafana_folder** | [**ResourceRemoteInfoGrafanaFolder**](ResourceRemoteInfoGrafanaFolder.md) |  | [optional] 
**grafana_dashboard** | [**ResourceRemoteInfoGrafanaDashboard**](ResourceRemoteInfoGrafanaDashboard.md) |  | [optional] 
**grafana_role** | [**ResourceRemoteInfoGrafanaRole**](ResourceRemoteInfoGrafanaRole.md) |  | [optional] 
**zendesk_role** | [**ResourceRemoteInfoZendeskRole**](ResourceRemoteInfoZendeskRole.md) |  | [optional] 
**hubspot_role** | [**ResourceRemoteInfoHubspotRole**](ResourceRemoteInfoHubspotRole.md) |  | [optional] 
**alicloud_ram_role** | [**ResourceRemoteInfoAlicloudRamRole**](ResourceRemoteInfoAlicloudRamRole.md) |  | [optional] 
**alicloud_ecs_instance** | [**ResourceRemoteInfoAlicloudEcsInstance**](ResourceRemoteInfoAlicloudEcsInstance.md) |  | [optional] 
**zoom_role** | [**ResourceRemoteInfoZoomRole**](ResourceRemoteInfoZoomRole.md) |  | [optional] 
**zoom_license** | [**ResourceRemoteInfoZoomLicense**](ResourceRemoteInfoZoomLicense.md) |  | [optional] 
**linear_organization** | [**ResourceRemoteInfoLinearOrganization**](ResourceRemoteInfoLinearOrganization.md) |  | [optional] 
**linear_project** | [**ResourceRemoteInfoLinearProject**](ResourceRemoteInfoLinearProject.md) |  | [optional] 
**ramp_fund** | [**ResourceRemoteInfoRampFund**](ResourceRemoteInfoRampFund.md) |  | [optional] 
**ramp_role** | [**ResourceRemoteInfoRampRole**](ResourceRemoteInfoRampRole.md) |  | [optional] 
**wrike_user_type** | [**ResourceRemoteInfoWrikeUserType**](ResourceRemoteInfoWrikeUserType.md) |  | [optional] 
**databricks_catalog** | [**ResourceRemoteInfoDatabricksCatalog**](ResourceRemoteInfoDatabricksCatalog.md) |  | [optional] 
**databricks_schema** | [**ResourceRemoteInfoDatabricksSchema**](ResourceRemoteInfoDatabricksSchema.md) |  | [optional] 
**databricks_volume** | [**ResourceRemoteInfoDatabricksVolume**](ResourceRemoteInfoDatabricksVolume.md) |  | [optional] 
**databricks_function** | [**ResourceRemoteInfoDatabricksFunction**](ResourceRemoteInfoDatabricksFunction.md) |  | [optional] 
**databricks_model** | [**ResourceRemoteInfoDatabricksModel**](ResourceRemoteInfoDatabricksModel.md) |  | [optional] 
**databricks_service** | [**ResourceRemoteInfoDatabricksService**](ResourceRemoteInfoDatabricksService.md) |  | [optional] 
**vercel_role** | [**ResourceRemoteInfoVercelRole**](ResourceRemoteInfoVercelRole.md) |  | [optional] 
**vercel_project** | [**ResourceRemoteInfoVercelProject**](ResourceRemoteInfoVercelProject.md) |  | [optional] 
**axiom_role** | [**ResourceRemoteInfoAxiomRole**](ResourceRemoteInfoAxiomRole.md) |  | [optional] 
**axiom_custom_role** | [**ResourceRemoteInfoAxiomCustomRole**](ResourceRemoteInfoAxiomCustomRole.md) |  | [optional] 
**box_enterprise** | [**ResourceRemoteInfoBoxEnterprise**](ResourceRemoteInfoBoxEnterprise.md) |  | [optional] 
**box_folder** | [**ResourceRemoteInfoBoxFolder**](ResourceRemoteInfoBoxFolder.md) |  | [optional] 
**asana_workspace** | [**ResourceRemoteInfoAsanaWorkspace**](ResourceRemoteInfoAsanaWorkspace.md) |  | [optional] 
**azure_devops_project** | [**ResourceRemoteInfoAzureDevopsProject**](ResourceRemoteInfoAzureDevopsProject.md) |  | [optional] 
**azure_devops_organization** | [**ResourceRemoteInfoAzureDevopsOrganization**](ResourceRemoteInfoAzureDevopsOrganization.md) |  | [optional] 
**azure_devops_service_principal** | [**ResourceRemoteInfoAzureDevopsServicePrincipal**](ResourceRemoteInfoAzureDevopsServicePrincipal.md) |  | [optional] 
**azure_devops_repo** | [**ResourceRemoteInfoAzureDevopsRepo**](ResourceRemoteInfoAzureDevopsRepo.md) |  | [optional] 
**azure_devops_pipeline** | [**ResourceRemoteInfoAzureDevopsPipeline**](ResourceRemoteInfoAzureDevopsPipeline.md) |  | [optional] 
**azure_devops_service_connection** | [**ResourceRemoteInfoAzureDevopsServiceConnection**](ResourceRemoteInfoAzureDevopsServiceConnection.md) |  | [optional] 
**bitwarden_organization** | [**ResourceRemoteInfoBitwardenOrganization**](ResourceRemoteInfoBitwardenOrganization.md) |  | [optional] 
**calendly_role** | [**ResourceRemoteInfoCalendlyRole**](ResourceRemoteInfoCalendlyRole.md) |  | [optional] 
**calendly_event_type** | [**ResourceRemoteInfoCalendlyEventType**](ResourceRemoteInfoCalendlyEventType.md) |  | [optional] 
**miro_organization** | [**ResourceRemoteInfoMiroOrganization**](ResourceRemoteInfoMiroOrganization.md) |  | [optional] 
**miro_board** | [**ResourceRemoteInfoMiroBoard**](ResourceRemoteInfoMiroBoard.md) |  | [optional] 
**onelogin_app** | [**ResourceRemoteInfoOneloginApp**](ResourceRemoteInfoOneloginApp.md) |  | [optional] 
**supabase_organization** | [**ResourceRemoteInfoSupabaseOrganization**](ResourceRemoteInfoSupabaseOrganization.md) |  | [optional] 
**supabase_project** | [**ResourceRemoteInfoSupabaseProject**](ResourceRemoteInfoSupabaseProject.md) |  | [optional] 
**tray_workspace** | [**ResourceRemoteInfoTrayWorkspace**](ResourceRemoteInfoTrayWorkspace.md) |  | [optional] 
**tray_organization** | [**ResourceRemoteInfoTrayOrganization**](ResourceRemoteInfoTrayOrganization.md) |  | [optional] 
**rippling_department** | [**GroupRemoteInfoRipplingDepartment**](GroupRemoteInfoRipplingDepartment.md) |  | [optional] 
**slack_workspace** | [**ResourceRemoteInfoSlackWorkspace**](ResourceRemoteInfoSlackWorkspace.md) |  | [optional] 

## Example

```python
from opal_security.models.resource_remote_info import ResourceRemoteInfo

# TODO update the JSON string below
json = "{}"
# create an instance of ResourceRemoteInfo from a JSON string
resource_remote_info_instance = ResourceRemoteInfo.from_json(json)
# print the JSON string representation of the object
print(ResourceRemoteInfo.to_json())

# convert the object into a dict
resource_remote_info_dict = resource_remote_info_instance.to_dict()
# create an instance of ResourceRemoteInfo from a dict
resource_remote_info_from_dict = ResourceRemoteInfo.from_dict(resource_remote_info_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


