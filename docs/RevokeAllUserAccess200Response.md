# RevokeAllUserAccess200Response


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**success** | **bool** |  | 
**idp_sessions** | [**List[IdpSessionResult]**](IdpSessionResult.md) |  | 

## Example

```python
from opal_security.models.revoke_all_user_access200_response import RevokeAllUserAccess200Response

# TODO update the JSON string below
json = "{}"
# create an instance of RevokeAllUserAccess200Response from a JSON string
revoke_all_user_access200_response_instance = RevokeAllUserAccess200Response.from_json(json)
# print the JSON string representation of the object
print(RevokeAllUserAccess200Response.to_json())

# convert the object into a dict
revoke_all_user_access200_response_dict = revoke_all_user_access200_response_instance.to_dict()
# create an instance of RevokeAllUserAccess200Response from a dict
revoke_all_user_access200_response_from_dict = RevokeAllUserAccess200Response.from_dict(revoke_all_user_access200_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


