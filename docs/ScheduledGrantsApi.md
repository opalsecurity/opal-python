# opal_security.ScheduledGrantsApi

All URIs are relative to *https://api.opal.dev/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**cancel_scheduled_grant**](ScheduledGrantsApi.md#cancel_scheduled_grant) | **POST** /scheduled-grants/{id}/cancel | Cancel scheduled grant
[**get_scheduled_grants**](ScheduledGrantsApi.md#get_scheduled_grants) | **GET** /scheduled-grants | List scheduled grants
[**update_scheduled_grant**](ScheduledGrantsApi.md#update_scheduled_grant) | **PUT** /scheduled-grants/{id} | Update scheduled grant


# **cancel_scheduled_grant**
> cancel_scheduled_grant(id)

Cancel scheduled grant

Cancels a pending scheduled grant so its access is never granted. The user who would receive the access can cancel it; anyone else needs permission to edit the assignments of the grant's resource or group. Canceling a grant created by approving a request does not change the request's status; to withdraw the request itself, use `POST /requests/{id}/cancel`.

### Example

* Bearer Authentication (BearerAuth):

```python
import opal_security
from opal_security.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.opal.dev/v1
# See configuration.py for a list of all supported configuration parameters.
import opal_security as opal

configuration = opal.Configuration(
    host = "https://api.opal.dev/v1"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization: BearerAuth
configuration = opal.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with opal_security.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = opal_security.ScheduledGrantsApi(api_client)
    id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | The ID of the scheduled grant to cancel.

    try:
        # Cancel scheduled grant
        api_instance.cancel_scheduled_grant(id)
    except Exception as e:
        print("Exception when calling ScheduledGrantsApi->cancel_scheduled_grant: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **UUID**| The ID of the scheduled grant to cancel. | 

### Return type

void (empty response body)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: Not defined

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**204** | The scheduled grant was canceled. |  -  |
**403** | The caller cannot cancel this scheduled grant. |  -  |
**404** | The scheduled grant was not found, or has already been activated or canceled. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_scheduled_grants**
> PaginatedScheduledGrantsList get_scheduled_grants(resource_id=resource_id, group_id=group_id, user_id=user_id, status=status, method=method, cursor=cursor, page_size=page_size)

List scheduled grants

Returns the pending and failed scheduled grants for one resource, group, or user, oldest start first. A scheduled grant is approved access that is waiting for its start time; the recipient has no access until then. Set exactly one of `resource_id`, `group_id`, or `user_id`. Listing a resource's or group's grants requires read access to its assignments; listing a user's grants requires being that user or an admin. Returns an empty list when scheduled access requests are not enabled for your organization.

### Example

* Bearer Authentication (BearerAuth):

```python
import opal_security
from opal_security.models.paginated_scheduled_grants_list import PaginatedScheduledGrantsList
from opal_security.models.scheduled_grant_method_enum import ScheduledGrantMethodEnum
from opal_security.models.scheduled_grant_status_enum import ScheduledGrantStatusEnum
from opal_security.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.opal.dev/v1
# See configuration.py for a list of all supported configuration parameters.
import opal_security as opal

configuration = opal.Configuration(
    host = "https://api.opal.dev/v1"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization: BearerAuth
configuration = opal.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with opal_security.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = opal_security.ScheduledGrantsApi(api_client)
    resource_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | List the grants for this resource. (optional)
    group_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | List the grants for this group. (optional)
    user_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | List the grants this user will receive. (optional)
    status = opal_security.ScheduledGrantStatusEnum() # ScheduledGrantStatusEnum | Only return grants with this status. Omit to return both. (optional)
    method = opal_security.ScheduledGrantMethodEnum() # ScheduledGrantMethodEnum | Only return grants created this way. Omit to return both. (optional)
    cursor = 'cD0yMDIxLTAxLTA2KzAzJTNBMjQlM0E1My40MzQzMjYlMkIwMCUzQTAw' # str | The pagination cursor value. (optional)
    page_size = 50 # int | Number of results to return per page. Default is 50. (optional)

    try:
        # List scheduled grants
        api_response = api_instance.get_scheduled_grants(resource_id=resource_id, group_id=group_id, user_id=user_id, status=status, method=method, cursor=cursor, page_size=page_size)
        print("The response of ScheduledGrantsApi->get_scheduled_grants:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ScheduledGrantsApi->get_scheduled_grants: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **resource_id** | **UUID**| List the grants for this resource. | [optional] 
 **group_id** | **UUID**| List the grants for this group. | [optional] 
 **user_id** | **UUID**| List the grants this user will receive. | [optional] 
 **status** | [**ScheduledGrantStatusEnum**](.md)| Only return grants with this status. Omit to return both. | [optional] 
 **method** | [**ScheduledGrantMethodEnum**](.md)| Only return grants created this way. Omit to return both. | [optional] 
 **cursor** | **str**| The pagination cursor value. | [optional] 
 **page_size** | **int**| Number of results to return per page. Default is 50. | [optional] 

### Return type

[**PaginatedScheduledGrantsList**](PaginatedScheduledGrantsList.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | A page of scheduled grants. |  -  |
**400** | Not exactly one of &#x60;resource_id&#x60;, &#x60;group_id&#x60;, or &#x60;user_id&#x60; is set, or the cursor is invalid. |  -  |
**403** | The caller cannot view the grants for this resource, group, or user. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **update_scheduled_grant**
> ScheduledGrant update_scheduled_grant(id, update_scheduled_grant_info)

Update scheduled grant

Sets when a pending scheduled grant starts and how long its access lasts. Requires permission to edit the assignments of the grant's resource or group. Only grants added directly by an admin can be updated; a grant created by approving a request keeps its approved window, so cancel the request and submit a new one instead.

### Example

* Bearer Authentication (BearerAuth):

```python
import opal_security
from opal_security.models.scheduled_grant import ScheduledGrant
from opal_security.models.update_scheduled_grant_info import UpdateScheduledGrantInfo
from opal_security.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.opal.dev/v1
# See configuration.py for a list of all supported configuration parameters.
import opal_security as opal

configuration = opal.Configuration(
    host = "https://api.opal.dev/v1"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization: BearerAuth
configuration = opal.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with opal_security.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = opal_security.ScheduledGrantsApi(api_client)
    id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | The ID of the scheduled grant to update.
    update_scheduled_grant_info = opal_security.UpdateScheduledGrantInfo() # UpdateScheduledGrantInfo | 

    try:
        # Update scheduled grant
        api_response = api_instance.update_scheduled_grant(id, update_scheduled_grant_info)
        print("The response of ScheduledGrantsApi->update_scheduled_grant:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ScheduledGrantsApi->update_scheduled_grant: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **UUID**| The ID of the scheduled grant to update. | 
 **update_scheduled_grant_info** | [**UpdateScheduledGrantInfo**](UpdateScheduledGrantInfo.md)|  | 

### Return type

[**ScheduledGrant**](ScheduledGrant.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The updated scheduled grant. |  -  |
**400** | The grant was created from a request, &#x60;start_at&#x60; is not in the future, &#x60;duration_minutes&#x60; is out of range, or scheduled access requests are not enabled for your organization. |  -  |
**403** | The caller cannot edit the assignments of the grant&#39;s resource or group. |  -  |
**404** | The scheduled grant was not found, or has already been activated or canceled. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

