# IdpSessionResult

The result of ending a user's sign-in sessions at one identity provider connection. 

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**connection_id** | **UUID** | The ID of the identity provider connection. | 
**connection_type** | **str** | The type of the connection, e.g. OKTA_DIRECTORY or AZURE_AD. | 
**status** | **str** | ENDED: the user&#39;s sessions were ended. PERMISSION_MISSING: Opal&#39;s integration lacks the permission to end sessions; &#x60;message&#x60; names it. USER_NOT_FOUND: the identity provider has no such user. FAILED: the call failed; see &#x60;retryable&#x60; and &#x60;message&#x60;.  | 
**retryable** | **bool** | Whether repeating the call could succeed. | 
**message** | **str** | Why the sessions were not ended. Absent when status is ENDED. | [optional] 

## Example

```python
from opal_security.models.idp_session_result import IdpSessionResult

# TODO update the JSON string below
json = "{}"
# create an instance of IdpSessionResult from a JSON string
idp_session_result_instance = IdpSessionResult.from_json(json)
# print the JSON string representation of the object
print(IdpSessionResult.to_json())

# convert the object into a dict
idp_session_result_dict = idp_session_result_instance.to_dict()
# create an instance of IdpSessionResult from a dict
idp_session_result_from_dict = IdpSessionResult.from_dict(idp_session_result_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


