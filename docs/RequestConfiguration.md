# RequestConfiguration

# Request Configuration Object ### Description The `RequestConfiguration` object is used to represent a request configuration.  ### Usage Example Returned from the `GET Request Configurations` endpoint.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**condition** | [**Condition**](Condition.md) | The condition for the request configuration. | [optional] 
**allow_requests** | **bool** | A bool representing whether or not to allow requests for this resource. | 
**auto_approval** | **bool** | A bool representing whether or not to automatically approve requests for this resource. | 
**require_mfa_to_request** | **bool** | A bool representing whether or not to require MFA for requesting access to this resource. | 
**max_duration_minutes** | **int** | The maximum duration for which the resource can be requested (in minutes). Capped at 1 year (525600) unless a longer maximum has been enabled for your organization. Use -1 for an indefinite duration. | [optional] 
**recommended_duration_minutes** | **int** | The recommended duration for which the resource should be requested (in minutes). -1 represents an indefinite duration. | [optional] 
**require_support_ticket** | **bool** | A bool representing whether or not access requests to the resource require an access ticket. | 
**reason_optional** | **bool** | A bool representing whether the reason field is optional for requests. | [optional] 
**extensions_duration_in_minutes** | **int** | The duration for which access can be extended (in minutes). Set to 0 to disable extensions. When &gt; 0, extensions are enabled for the specified duration. | [optional] 
**disable_skip_level_escalation** | **bool** | When true, requesters cannot escalate requests to their skip-level manager. When any item in a request has this set to true, the escalation button is disabled and the action is blocked. Defaults to false. | [optional] 
**disable_scheduled_grants** | **bool** | When true, requesters cannot choose a future start time for access. When any item in a request has this set to true, a request with a future start time is rejected. Defaults to false. | [optional] 
**request_template_id** | **UUID** | The ID of the associated request template. | [optional] 
**reviewer_stages** | [**List[ReviewerStage]**](ReviewerStage.md) | The list of reviewer stages for the request configuration. | [optional] 
**priority** | **int** | The priority of the request configuration. | 

## Example

```python
from opal_security.models.request_configuration import RequestConfiguration

# TODO update the JSON string below
json = "{}"
# create an instance of RequestConfiguration from a JSON string
request_configuration_instance = RequestConfiguration.from_json(json)
# print the JSON string representation of the object
print(RequestConfiguration.to_json())

# convert the object into a dict
request_configuration_dict = request_configuration_instance.to_dict()
# create an instance of RequestConfiguration from a dict
request_configuration_from_dict = RequestConfiguration.from_dict(request_configuration_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


