# opal_security.GroupsApi

All URIs are relative to *https://api.opal.dev/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**add_group_containing_group**](GroupsApi.md#add_group_containing_group) | **POST** /groups/{group_id}/containing-groups | 
[**add_group_resource**](GroupsApi.md#add_group_resource) | **POST** /groups/{group_id}/resources/{resource_id} | 
[**add_group_user**](GroupsApi.md#add_group_user) | **POST** /groups/{group_id}/users/{user_id} | 
[**check_groups_requestable**](GroupsApi.md#check_groups_requestable) | **POST** /groups/requestable/check | Check requestability of many groups
[**create_group**](GroupsApi.md#create_group) | **POST** /groups | 
[**delete_group**](GroupsApi.md#delete_group) | **DELETE** /groups/{group_id} | 
[**delete_group_custom_attribute_by_key**](GroupsApi.md#delete_group_custom_attribute_by_key) | **DELETE** /groups/{group_id}/custom-attributes/{attribute_key} | 
[**delete_group_resource**](GroupsApi.md#delete_group_resource) | **DELETE** /groups/{group_id}/resources/{resource_id} | 
[**delete_group_user**](GroupsApi.md#delete_group_user) | **DELETE** /groups/{group_id}/users/{user_id} | 
[**get_group**](GroupsApi.md#get_group) | **GET** /groups/{group_id} | Get group by ID
[**get_group_access_levels**](GroupsApi.md#get_group_access_levels) | **GET** /groups/{group_id}/access_levels | Get group access levels
[**get_group_break_glass_users**](GroupsApi.md#get_group_break_glass_users) | **GET** /groups/{group_id}/break-glass-users | 
[**get_group_configuration_template**](GroupsApi.md#get_group_configuration_template) | **GET** /groups/{group_id}/configuration-template | Get the ID of the configuration template linked to a group
[**get_group_containing_group**](GroupsApi.md#get_group_containing_group) | **GET** /groups/{group_id}/containing-groups/{containing_group_id} | Get nested group by ID
[**get_group_containing_groups**](GroupsApi.md#get_group_containing_groups) | **GET** /groups/{group_id}/containing-groups | Get nested groups
[**get_group_custom_attributes**](GroupsApi.md#get_group_custom_attributes) | **GET** /groups/{group_id}/custom-attributes | 
[**get_group_groups**](GroupsApi.md#get_group_groups) | **GET** /groups/{group_id}/groups | Get member groups
[**get_group_message_channels**](GroupsApi.md#get_group_message_channels) | **GET** /groups/{group_id}/message-channels | 
[**get_group_on_call_schedules**](GroupsApi.md#get_group_on_call_schedules) | **GET** /groups/{group_id}/on-call-schedules | 
[**get_group_requestable_to_user**](GroupsApi.md#get_group_requestable_to_user) | **GET** /groups/{group_id}/requestable/users/{user_id} | 
[**get_group_resources**](GroupsApi.md#get_group_resources) | **GET** /groups/{group_id}/resources | 
[**get_group_reviewer_stages**](GroupsApi.md#get_group_reviewer_stages) | **GET** /groups/{group_id}/reviewer-stages | 
[**get_group_reviewers**](GroupsApi.md#get_group_reviewers) | **GET** /groups/{group_id}/reviewers | 
[**get_group_tags**](GroupsApi.md#get_group_tags) | **GET** /groups/{group_id}/tags | 
[**get_group_users**](GroupsApi.md#get_group_users) | **GET** /groups/{group_id}/users | 
[**get_group_visibility**](GroupsApi.md#get_group_visibility) | **GET** /groups/{group_id}/visibility | 
[**get_group_visible_to_user**](GroupsApi.md#get_group_visible_to_user) | **GET** /groups/{group_id}/visible/users/{user_id} | 
[**get_groups**](GroupsApi.md#get_groups) | **GET** /groups | Get groups
[**get_user_groups**](GroupsApi.md#get_user_groups) | **GET** /groups/users/{user_id} | 
[**patch_group_custom_attributes**](GroupsApi.md#patch_group_custom_attributes) | **PATCH** /groups/{group_id}/custom-attributes | 
[**remove_group_containing_group**](GroupsApi.md#remove_group_containing_group) | **DELETE** /groups/{group_id}/containing-groups/{containing_group_id} | 
[**set_group_break_glass_users**](GroupsApi.md#set_group_break_glass_users) | **PUT** /groups/{group_id}/break-glass-users | 
[**set_group_custom_attributes**](GroupsApi.md#set_group_custom_attributes) | **PUT** /groups/{group_id}/custom-attributes | 
[**set_group_message_channels**](GroupsApi.md#set_group_message_channels) | **PUT** /groups/{group_id}/message-channels | 
[**set_group_on_call_schedules**](GroupsApi.md#set_group_on_call_schedules) | **PUT** /groups/{group_id}/on-call-schedules | 
[**set_group_resources**](GroupsApi.md#set_group_resources) | **PUT** /groups/{group_id}/resources | 
[**set_group_reviewer_stages**](GroupsApi.md#set_group_reviewer_stages) | **PUT** /groups/{group_id}/reviewer-stages | 
[**set_group_reviewers**](GroupsApi.md#set_group_reviewers) | **PUT** /groups/{group_id}/reviewers | 
[**set_group_visibility**](GroupsApi.md#set_group_visibility) | **PUT** /groups/{group_id}/visibility | 
[**update_group_configuration_template**](GroupsApi.md#update_group_configuration_template) | **PUT** /groups/{group_id}/configuration-template | Set the ID of the configuration template linked to a group
[**update_group_user**](GroupsApi.md#update_group_user) | **PUT** /groups/{group_id}/users/{user_id} | 
[**update_groups**](GroupsApi.md#update_groups) | **PUT** /groups | 


# **add_group_containing_group**
> GroupContainingGroup add_group_containing_group(group_id, group_containing_group)

Creates a new containing group.

### Example

* Bearer Authentication (BearerAuth):

```python
import opal_security
from opal_security.models.group_containing_group import GroupContainingGroup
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
    api_instance = opal_security.GroupsApi(api_client)
    group_id = UUID('4baf8423-db0a-4037-a4cf-f79c60cb67a5') # UUID | The ID of the group.
    group_containing_group = opal_security.GroupContainingGroup() # GroupContainingGroup | 

    try:
        api_response = api_instance.add_group_containing_group(group_id, group_containing_group)
        print("The response of GroupsApi->add_group_containing_group:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling GroupsApi->add_group_containing_group: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **group_id** | **UUID**| The ID of the group. | 
 **group_containing_group** | [**GroupContainingGroup**](GroupContainingGroup.md)|  | 

### Return type

[**GroupContainingGroup**](GroupContainingGroup.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The created &#x60;GroupContainingGroup&#x60; object. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **add_group_resource**
> GroupResource add_group_resource(group_id, resource_id, access_level_remote_id=access_level_remote_id, add_group_resource_request=add_group_resource_request)

Adds a resource to a group.

### Example

* Bearer Authentication (BearerAuth):

```python
import opal_security
from opal_security.models.add_group_resource_request import AddGroupResourceRequest
from opal_security.models.group_resource import GroupResource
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
    api_instance = opal_security.GroupsApi(api_client)
    group_id = UUID('4baf8423-db0a-4037-a4cf-f79c60cb67a5') # UUID | The ID of the group.
    resource_id = UUID('4baf8423-db0a-4037-a4cf-f79c60cb67a5') # UUID | The ID of the resource.
    access_level_remote_id = 'arn:aws:iam::590304332660:role/AdministratorAccess' # str | The remote ID of the access level to grant to this user. If omitted, the default access level remote ID value (empty string) is used. (optional)
    add_group_resource_request = opal_security.AddGroupResourceRequest() # AddGroupResourceRequest |  (optional)

    try:
        api_response = api_instance.add_group_resource(group_id, resource_id, access_level_remote_id=access_level_remote_id, add_group_resource_request=add_group_resource_request)
        print("The response of GroupsApi->add_group_resource:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling GroupsApi->add_group_resource: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **group_id** | **UUID**| The ID of the group. | 
 **resource_id** | **UUID**| The ID of the resource. | 
 **access_level_remote_id** | **str**| The remote ID of the access level to grant to this user. If omitted, the default access level remote ID value (empty string) is used. | [optional] 
 **add_group_resource_request** | [**AddGroupResourceRequest**](AddGroupResourceRequest.md)|  | [optional] 

### Return type

[**GroupResource**](GroupResource.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The created &#x60;GroupResource&#x60; object. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **add_group_user**
> GroupUser add_group_user(group_id, user_id, duration_minutes=duration_minutes, access_level_remote_id=access_level_remote_id, add_group_user_request=add_group_user_request)

Adds a user to this group.

### Example

* Bearer Authentication (BearerAuth):

```python
import opal_security
from opal_security.models.add_group_user_request import AddGroupUserRequest
from opal_security.models.group_user import GroupUser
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
    api_instance = opal_security.GroupsApi(api_client)
    group_id = UUID('4baf8423-db0a-4037-a4cf-f79c60cb67a5') # UUID | The ID of the group.
    user_id = UUID('f92aa855-cea9-4814-b9d8-f2a60d3e4a06') # UUID | The ID of the user to add.
    duration_minutes = 60 # int | The duration for which the group can be accessed (in minutes). Use 0 to set to indefinite. (optional)
    access_level_remote_id = 'arn:aws:iam::590304332660:role/AdministratorAccess' # str | The remote ID of the access level to grant to this user. If omitted, the default access level remote ID value (empty string) is used. (optional)
    add_group_user_request = opal_security.AddGroupUserRequest() # AddGroupUserRequest |  (optional)

    try:
        api_response = api_instance.add_group_user(group_id, user_id, duration_minutes=duration_minutes, access_level_remote_id=access_level_remote_id, add_group_user_request=add_group_user_request)
        print("The response of GroupsApi->add_group_user:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling GroupsApi->add_group_user: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **group_id** | **UUID**| The ID of the group. | 
 **user_id** | **UUID**| The ID of the user to add. | 
 **duration_minutes** | **int**| The duration for which the group can be accessed (in minutes). Use 0 to set to indefinite. | [optional] 
 **access_level_remote_id** | **str**| The remote ID of the access level to grant to this user. If omitted, the default access level remote ID value (empty string) is used. | [optional] 
 **add_group_user_request** | [**AddGroupUserRequest**](AddGroupUserRequest.md)|  | [optional] 

### Return type

[**GroupUser**](GroupUser.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The GroupUser that was created. |  -  |
**400** | The request body is invalid, or &#x60;acting_user_id&#x60; names a system or service user, or a user who is not active in the identity provider. |  -  |
**403** | The caller is not allowed to edit assignments on this group, or is not allowed to act for users. |  -  |
**404** | The group, user, or user named by &#x60;acting_user_id&#x60; was not found. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **check_groups_requestable**
> BatchRequestabilityCheckResponse check_groups_requestable(batch_requestability_check_request)

Check requestability of many groups

Checks whether a user can request each of up to 100 groups, with the same evaluation and
permission rule as `GET /groups/{group_id}/requestable/users/{user_id}`. Duplicate IDs are
dropped and results keep the order of first appearance. A group that does not exist in your
organization (or, on a self-check without CHECK_REQUESTABILITY, that you cannot read) is
returned with `requestable: false` and reason `NOT_FOUND`. This is a read-only evaluation:
read-only API tokens may call it even though the method is POST.


### Example

* Bearer Authentication (BearerAuth):

```python
import opal_security
from opal_security.models.batch_requestability_check_request import BatchRequestabilityCheckRequest
from opal_security.models.batch_requestability_check_response import BatchRequestabilityCheckResponse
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
    api_instance = opal_security.GroupsApi(api_client)
    batch_requestability_check_request = opal_security.BatchRequestabilityCheckRequest() # BatchRequestabilityCheckRequest | 

    try:
        # Check requestability of many groups
        api_response = api_instance.check_groups_requestable(batch_requestability_check_request)
        print("The response of GroupsApi->check_groups_requestable:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling GroupsApi->check_groups_requestable: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **batch_requestability_check_request** | [**BatchRequestabilityCheckRequest**](BatchRequestabilityCheckRequest.md)|  | 

### Return type

[**BatchRequestabilityCheckResponse**](BatchRequestabilityCheckResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Requestability of each group, in request order. |  -  |
**400** | Malformed body, empty ids, or more than 100 ids. |  -  |
**403** | The caller is checking another user (or requester) and is not an Opal admin or holder of the CHECK_REQUESTABILITY permission. |  -  |
**404** | The user_id or requester_id was not found. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **create_group**
> Group create_group(create_group_info)

Creates an Opal group or [imports a remote group](https://docs.opal.dev/reference/end-system-objects).

### Example

* Bearer Authentication (BearerAuth):

```python
import opal_security
from opal_security.models.create_group_info import CreateGroupInfo
from opal_security.models.group import Group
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
    api_instance = opal_security.GroupsApi(api_client)
    create_group_info = opal_security.CreateGroupInfo() # CreateGroupInfo | 

    try:
        api_response = api_instance.create_group(create_group_info)
        print("The response of GroupsApi->create_group:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling GroupsApi->create_group: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_group_info** | [**CreateGroupInfo**](CreateGroupInfo.md)|  | 

### Return type

[**Group**](Group.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The group just created. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **delete_group**
> delete_group(group_id)

Deletes a group.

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
    api_instance = opal_security.GroupsApi(api_client)
    group_id = UUID('4baf8423-db0a-4037-a4cf-f79c60cb67a5') # UUID | The ID of the group.

    try:
        api_instance.delete_group(group_id)
    except Exception as e:
        print("Exception when calling GroupsApi->delete_group: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **group_id** | **UUID**| The ID of the group. | 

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
**200** | The group was successfully deleted. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **delete_group_custom_attribute_by_key**
> delete_group_custom_attribute_by_key(group_id, attribute_key)

Removes a single custom attribute key from a group.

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
    api_instance = opal_security.GroupsApi(api_client)
    group_id = UUID('4baf8423-db0a-4037-a4cf-f79c60cb67b5') # UUID | The ID of the group.
    attribute_key = 'environment' # str | The custom attribute key to remove.

    try:
        api_instance.delete_group_custom_attribute_by_key(group_id, attribute_key)
    except Exception as e:
        print("Exception when calling GroupsApi->delete_group_custom_attribute_by_key: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **group_id** | **UUID**| The ID of the group. | 
 **attribute_key** | **str**| The custom attribute key to remove. | 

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
**200** | The custom attribute was successfully removed. |  -  |
**404** | The group or attribute key was not found. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **delete_group_resource**
> delete_group_resource(group_id, resource_id, access_level_remote_id=access_level_remote_id)

Removes a resource from a group.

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
    api_instance = opal_security.GroupsApi(api_client)
    group_id = UUID('4baf8423-db0a-4037-a4cf-f79c60cb67a5') # UUID | The ID of the group.
    resource_id = UUID('4baf8423-db0a-4037-a4cf-f79c60cb67a5') # UUID | The ID of the resource.
    access_level_remote_id = 'arn:aws:iam::590304332660:role/AdministratorAccess' # str | The remote ID of the access level for which the group has direct access. If omitted, the default access level remote ID value (empty string) is assumed. (optional)

    try:
        api_instance.delete_group_resource(group_id, resource_id, access_level_remote_id=access_level_remote_id)
    except Exception as e:
        print("Exception when calling GroupsApi->delete_group_resource: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **group_id** | **UUID**| The ID of the group. | 
 **resource_id** | **UUID**| The ID of the resource. | 
 **access_level_remote_id** | **str**| The remote ID of the access level for which the group has direct access. If omitted, the default access level remote ID value (empty string) is assumed. | [optional] 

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
**200** | The group&#39;s access was successfully removed from this resource. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **delete_group_user**
> delete_group_user(group_id, user_id, access_level_remote_id=access_level_remote_id, delete_group_user_request=delete_group_user_request)

Removes a user's access from this group.

### Example

* Bearer Authentication (BearerAuth):

```python
import opal_security
from opal_security.models.delete_group_user_request import DeleteGroupUserRequest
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
    api_instance = opal_security.GroupsApi(api_client)
    group_id = UUID('4baf8423-db0a-4037-a4cf-f79c60cb67a5') # UUID | The ID of the group.
    user_id = UUID('f92aa855-cea9-4814-b9d8-f2a60d3e4a06') # UUID | The ID of a user to remove from this group.
    access_level_remote_id = '30' # str | The remote ID of the access level for which this user has direct access. If omitted, the default access level remote ID value (empty string) is assumed. (optional)
    delete_group_user_request = opal_security.DeleteGroupUserRequest() # DeleteGroupUserRequest |  (optional)

    try:
        api_instance.delete_group_user(group_id, user_id, access_level_remote_id=access_level_remote_id, delete_group_user_request=delete_group_user_request)
    except Exception as e:
        print("Exception when calling GroupsApi->delete_group_user: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **group_id** | **UUID**| The ID of the group. | 
 **user_id** | **UUID**| The ID of a user to remove from this group. | 
 **access_level_remote_id** | **str**| The remote ID of the access level for which this user has direct access. If omitted, the default access level remote ID value (empty string) is assumed. | [optional] 
 **delete_group_user_request** | [**DeleteGroupUserRequest**](DeleteGroupUserRequest.md)|  | [optional] 

### Return type

void (empty response body)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: Not defined

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | This user&#39;s access was successfully removed from this group. |  -  |
**400** | The request body is invalid, or &#x60;acting_user_id&#x60; names a system or service user, or a user who is not active in the identity provider. |  -  |
**403** | The caller is not allowed to edit assignments on this group, or is not allowed to act for users. |  -  |
**404** | The group, user, or user named by &#x60;acting_user_id&#x60; was not found. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_group**
> Group get_group(group_id)

Get group by ID

Returns a `Group` object.

### Example

* Bearer Authentication (BearerAuth):

```python
import opal_security
from opal_security.models.group import Group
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
    api_instance = opal_security.GroupsApi(api_client)
    group_id = UUID('32acc112-21ff-4669-91c2-21e27683eaa1') # UUID | The ID of the group.

    try:
        # Get group by ID
        api_response = api_instance.get_group(group_id)
        print("The response of GroupsApi->get_group:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling GroupsApi->get_group: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **group_id** | **UUID**| The ID of the group. | 

### Return type

[**Group**](Group.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The requested &#x60;Group&#x60;. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_group_access_levels**
> GroupAccessLevelList get_group_access_levels(group_id)

Get group access levels

Returns the list of access levels defined for the group. Groups that only offer default (unnamed) access return an empty list.

### Example

* Bearer Authentication (BearerAuth):

```python
import opal_security
from opal_security.models.group_access_level_list import GroupAccessLevelList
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
    api_instance = opal_security.GroupsApi(api_client)
    group_id = UUID('4baf8423-db0a-4037-a4cf-f79c60cb67a5') # UUID | The ID of the group whose access levels to return.

    try:
        # Get group access levels
        api_response = api_instance.get_group_access_levels(group_id)
        print("The response of GroupsApi->get_group_access_levels:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling GroupsApi->get_group_access_levels: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **group_id** | **UUID**| The ID of the group whose access levels to return. | 

### Return type

[**GroupAccessLevelList**](GroupAccessLevelList.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The access levels defined for the group. |  -  |
**404** | Group not found. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_group_break_glass_users**
> UserIDList get_group_break_glass_users(group_id)

Gets the break glass user IDs for a group. Deleted users linked on the configuration are omitted so a GET→PUT round-trip is a no-op.

### Example

* Bearer Authentication (BearerAuth):

```python
import opal_security
from opal_security.models.user_id_list import UserIDList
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
    api_instance = opal_security.GroupsApi(api_client)
    group_id = UUID('4baf8423-db0a-4037-a4cf-f79c60cb67a5') # UUID | The ID of the group.

    try:
        api_response = api_instance.get_group_break_glass_users(group_id)
        print("The response of GroupsApi->get_group_break_glass_users:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling GroupsApi->get_group_break_glass_users: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **group_id** | **UUID**| The ID of the group. | 

### Return type

[**UserIDList**](UserIDList.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The break glass user IDs for the group. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_group_configuration_template**
> GroupConfigurationTemplate get_group_configuration_template(group_id)

Get the ID of the configuration template linked to a group

Returns the ID of the configuration template that the group is currently
linked to. The response body is
`{"configuration_template_id": "<uuid>" | null}`:

  * `<uuid>` is the ID of the configuration template the group is linked to.
  * `null` means the group is not linked to any configuration template
    and uses its own private configuration.

This endpoint only exposes the link between a group and a configuration
template — it does not return the template's own fields (name,
description, request configurations, visibility, etc.). To read those,
call `GET /configuration-templates/{configuration_template_id}` with the
ID returned here.


### Example

* Bearer Authentication (BearerAuth):

```python
import opal_security
from opal_security.models.group_configuration_template import GroupConfigurationTemplate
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
    api_instance = opal_security.GroupsApi(api_client)
    group_id = UUID('4baf8423-db0a-4037-a4cf-f79c60cb67a5') # UUID | The ID of the group whose configuration template link is being read.

    try:
        # Get the ID of the configuration template linked to a group
        api_response = api_instance.get_group_configuration_template(group_id)
        print("The response of GroupsApi->get_group_configuration_template:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling GroupsApi->get_group_configuration_template: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **group_id** | **UUID**| The ID of the group whose configuration template link is being read. | 

### Return type

[**GroupConfigurationTemplate**](GroupConfigurationTemplate.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The ID of the configuration template currently linked to the group, or &#x60;null&#x60; if the group uses its own private configuration. |  -  |
**403** | The caller is not authorized to view this group. |  -  |
**404** | The group was not found. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_group_containing_group**
> GroupContainingGroup get_group_containing_group(group_id, containing_group_id)

Get nested group by ID

Gets a specific containing group for a group.

### Example

* Bearer Authentication (BearerAuth):

```python
import opal_security
from opal_security.models.group_containing_group import GroupContainingGroup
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
    api_instance = opal_security.GroupsApi(api_client)
    group_id = UUID('4baf8423-db0a-4037-a4cf-f79c60cb67a5') # UUID | The ID of the group.
    containing_group_id = UUID('4baf8423-db0a-4037-a4cf-f79c60cb67a5') # UUID | The ID of the containing group.

    try:
        # Get nested group by ID
        api_response = api_instance.get_group_containing_group(group_id, containing_group_id)
        print("The response of GroupsApi->get_group_containing_group:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling GroupsApi->get_group_containing_group: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **group_id** | **UUID**| The ID of the group. | 
 **containing_group_id** | **UUID**| The ID of the containing group. | 

### Return type

[**GroupContainingGroup**](GroupContainingGroup.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The created &#x60;GroupContainingGroup&#x60; object. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_group_containing_groups**
> GroupContainingGroupList get_group_containing_groups(group_id, access_level_remote_id=access_level_remote_id)

Get nested groups

Gets the list of groups that the group gives access to.

### Example

* Bearer Authentication (BearerAuth):

```python
import opal_security
from opal_security.models.group_containing_group_list import GroupContainingGroupList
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
    api_instance = opal_security.GroupsApi(api_client)
    group_id = UUID('4baf8423-db0a-4037-a4cf-f79c60cb67a5') # UUID | The ID of the group.
    access_level_remote_id = 'arn:aws:iam::590304332660:role/AdministratorAccess' # str | The access level's remote ID to filter by. (optional)

    try:
        # Get nested groups
        api_response = api_instance.get_group_containing_groups(group_id, access_level_remote_id=access_level_remote_id)
        print("The response of GroupsApi->get_group_containing_groups:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling GroupsApi->get_group_containing_groups: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **group_id** | **UUID**| The ID of the group. | 
 **access_level_remote_id** | **str**| The access level&#39;s remote ID to filter by. | [optional] 

### Return type

[**GroupContainingGroupList**](GroupContainingGroupList.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The groups that the group gives access to. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_group_custom_attributes**
> CustomAttributesList get_group_custom_attributes(group_id)

Returns all custom attributes set on the group.

### Example

* Bearer Authentication (BearerAuth):

```python
import opal_security
from opal_security.models.custom_attributes_list import CustomAttributesList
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
    api_instance = opal_security.GroupsApi(api_client)
    group_id = UUID('1b978423-db0a-4037-a4cf-f79c60cb67b3') # UUID | The ID of the group whose custom attributes to return.

    try:
        api_response = api_instance.get_group_custom_attributes(group_id)
        print("The response of GroupsApi->get_group_custom_attributes:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling GroupsApi->get_group_custom_attributes: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **group_id** | **UUID**| The ID of the group whose custom attributes to return. | 

### Return type

[**CustomAttributesList**](CustomAttributesList.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The custom attributes set on the group. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_group_groups**
> GroupMemberGroupList get_group_groups(group_id)

Get member groups

Gets the list of groups that are nested directly in the group (its member groups).

### Example

* Bearer Authentication (BearerAuth):

```python
import opal_security
from opal_security.models.group_member_group_list import GroupMemberGroupList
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
    api_instance = opal_security.GroupsApi(api_client)
    group_id = UUID('4baf8423-db0a-4037-a4cf-f79c60cb67a5') # UUID | The ID of the group.

    try:
        # Get member groups
        api_response = api_instance.get_group_groups(group_id)
        print("The response of GroupsApi->get_group_groups:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling GroupsApi->get_group_groups: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **group_id** | **UUID**| The ID of the group. | 

### Return type

[**GroupMemberGroupList**](GroupMemberGroupList.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The groups nested directly in the group. |  -  |
**403** | The caller is not authorized to view this group. |  -  |
**404** | The group was not found. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_group_message_channels**
> MessageChannelList get_group_message_channels(group_id)

Gets the list of audit and reviewer message channels attached to a group.

### Example

* Bearer Authentication (BearerAuth):

```python
import opal_security
from opal_security.models.message_channel_list import MessageChannelList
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
    api_instance = opal_security.GroupsApi(api_client)
    group_id = UUID('4baf8423-db0a-4037-a4cf-f79c60cb67a5') # UUID | The ID of the group.

    try:
        api_response = api_instance.get_group_message_channels(group_id)
        print("The response of GroupsApi->get_group_message_channels:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling GroupsApi->get_group_message_channels: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **group_id** | **UUID**| The ID of the group. | 

### Return type

[**MessageChannelList**](MessageChannelList.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The audit and reviewer message channels attached to the group. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_group_on_call_schedules**
> OnCallScheduleList get_group_on_call_schedules(group_id)

Gets the list of on call schedules attached to a group.

### Example

* Bearer Authentication (BearerAuth):

```python
import opal_security
from opal_security.models.on_call_schedule_list import OnCallScheduleList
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
    api_instance = opal_security.GroupsApi(api_client)
    group_id = UUID('4baf8423-db0a-4037-a4cf-f79c60cb67a5') # UUID | The ID of the group.

    try:
        api_response = api_instance.get_group_on_call_schedules(group_id)
        print("The response of GroupsApi->get_group_on_call_schedules:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling GroupsApi->get_group_on_call_schedules: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **group_id** | **UUID**| The ID of the group. | 

### Return type

[**OnCallScheduleList**](OnCallScheduleList.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The on call schedules attached to the group. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_group_requestable_to_user**
> UserRequestabilityCheck get_group_requestable_to_user(group_id, user_id, access_level_remote_id=access_level_remote_id, requester_id=requester_id)

Checks whether a user can request this group, and at which access levels, using the same
request-configuration selection as Opal's Access Request page and `POST /requests`. Checking
another user (or a requester other than the caller) requires an Opal admin or a custom role
with the CHECK_REQUESTABILITY permission; a caller can always check their own requestability,
in which case a group they cannot read is reported as not found. Linked (non-source) groups
return requestable false with LINKED_GROUP_NOT_REQUESTABLE. Requestability does not factor
visibility.


### Example

* Bearer Authentication (BearerAuth):

```python
import opal_security
from opal_security.models.user_requestability_check import UserRequestabilityCheck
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
    api_instance = opal_security.GroupsApi(api_client)
    group_id = UUID('4baf8423-db0a-4037-a4cf-f79c60cb67a5') # UUID | The ID of the group.
    user_id = UUID('f92aa855-cea9-4814-b9d8-f2a60d3e4a06') # UUID | The ID of the user the access would be for.
    access_level_remote_id = 'access_level_remote_id_example' # str | Optional access level remote ID to check a single level. Must be an access level of the group. Omit for groups without access levels.  (optional)
    requester_id = UUID('29827fb8-f2dd-4e80-9576-28e31e9934ac') # UUID | Optional ID of the person filling in the form when different from user_id. Adds the on-behalf check evaluated as that requester, following EnforceRequestOnBehalfOfUser.  (optional)

    try:
        api_response = api_instance.get_group_requestable_to_user(group_id, user_id, access_level_remote_id=access_level_remote_id, requester_id=requester_id)
        print("The response of GroupsApi->get_group_requestable_to_user:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling GroupsApi->get_group_requestable_to_user: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **group_id** | **UUID**| The ID of the group. | 
 **user_id** | **UUID**| The ID of the user the access would be for. | 
 **access_level_remote_id** | **str**| Optional access level remote ID to check a single level. Must be an access level of the group. Omit for groups without access levels.  | [optional] 
 **requester_id** | **UUID**| Optional ID of the person filling in the form when different from user_id. Adds the on-behalf check evaluated as that requester, following EnforceRequestOnBehalfOfUser.  | [optional] 

### Return type

[**UserRequestabilityCheck**](UserRequestabilityCheck.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Whether the user can request this group, and why. |  -  |
**400** | Malformed UUID or invalid access_level_remote_id. |  -  |
**403** | The caller is checking another user (or requester) and is not an Opal admin or holder of the CHECK_REQUESTABILITY permission. |  -  |
**404** | The group, user_id or requester_id was not found. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_group_resources**
> GroupResourceList get_group_resources(group_id)

Gets the list of resources that the group gives access to.

### Example

* Bearer Authentication (BearerAuth):

```python
import opal_security
from opal_security.models.group_resource_list import GroupResourceList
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
    api_instance = opal_security.GroupsApi(api_client)
    group_id = UUID('4baf8423-db0a-4037-a4cf-f79c60cb67a5') # UUID | The ID of the group.

    try:
        api_response = api_instance.get_group_resources(group_id)
        print("The response of GroupsApi->get_group_resources:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling GroupsApi->get_group_resources: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **group_id** | **UUID**| The ID of the group. | 

### Return type

[**GroupResourceList**](GroupResourceList.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The resources that the group gives access to. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_group_reviewer_stages**
> List[ReviewerStage] get_group_reviewer_stages(group_id)

Gets the list of reviewer stages for a group.

### Example

* Bearer Authentication (BearerAuth):

```python
import opal_security
from opal_security.models.reviewer_stage import ReviewerStage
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
    api_instance = opal_security.GroupsApi(api_client)
    group_id = UUID('4baf8423-db0a-4037-a4cf-f79c60cb67a5') # UUID | The ID of the group.

    try:
        api_response = api_instance.get_group_reviewer_stages(group_id)
        print("The response of GroupsApi->get_group_reviewer_stages:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling GroupsApi->get_group_reviewer_stages: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **group_id** | **UUID**| The ID of the group. | 

### Return type

[**List[ReviewerStage]**](ReviewerStage.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The reviewer stages for this group. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_group_reviewers**
> List[UUID] get_group_reviewers(group_id)

Gets the list of owner IDs of the reviewers for a group.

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
    api_instance = opal_security.GroupsApi(api_client)
    group_id = UUID('4baf8423-db0a-4037-a4cf-f79c60cb67a5') # UUID | The ID of the group.

    try:
        api_response = api_instance.get_group_reviewers(group_id)
        print("The response of GroupsApi->get_group_reviewers:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling GroupsApi->get_group_reviewers: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **group_id** | **UUID**| The ID of the group. | 

### Return type

**List[UUID]**

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The IDs of owners that are reviewers for this group. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_group_tags**
> TagsList get_group_tags(group_id)

Returns all tags applied to the group.

### Example

* Bearer Authentication (BearerAuth):

```python
import opal_security
from opal_security.models.tags_list import TagsList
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
    api_instance = opal_security.GroupsApi(api_client)
    group_id = UUID('1b978423-db0a-4037-a4cf-f79c60cb67b3') # UUID | The ID of the group whose tags to return.

    try:
        api_response = api_instance.get_group_tags(group_id)
        print("The response of GroupsApi->get_group_tags:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling GroupsApi->get_group_tags: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **group_id** | **UUID**| The ID of the group whose tags to return. | 

### Return type

[**TagsList**](TagsList.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The tags applied to the group. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_group_users**
> GroupUserList get_group_users(group_id, cursor=cursor, page_size=page_size)

Gets the list of users for this group.

### Example

* Bearer Authentication (BearerAuth):

```python
import opal_security
from opal_security.models.group_user_list import GroupUserList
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
    api_instance = opal_security.GroupsApi(api_client)
    group_id = UUID('4baf8423-db0a-4037-a4cf-f79c60cb67a5') # UUID | The ID of the group.
    cursor = 'cD0yMDIxLTAxLTA2KzAzJTNBMjQlM0E1My40MzQzMjYlMkIwMCUzQTAw' # str | The pagination cursor value. (optional)
    page_size = 200 # int | Number of results to return per page, up to 1000. When set (or when a cursor is provided), the response contains a single page of results and a `next` cursor; the default page size is 200. When both page_size and cursor are omitted, the entire group membership is returned in one response with no `next` cursor. For large groups, prefer setting page_size and following `next`. (optional)

    try:
        api_response = api_instance.get_group_users(group_id, cursor=cursor, page_size=page_size)
        print("The response of GroupsApi->get_group_users:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling GroupsApi->get_group_users: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **group_id** | **UUID**| The ID of the group. | 
 **cursor** | **str**| The pagination cursor value. | [optional] 
 **page_size** | **int**| Number of results to return per page, up to 1000. When set (or when a cursor is provided), the response contains a single page of results and a &#x60;next&#x60; cursor; the default page size is 200. When both page_size and cursor are omitted, the entire group membership is returned in one response with no &#x60;next&#x60; cursor. For large groups, prefer setting page_size and following &#x60;next&#x60;. | [optional] 

### Return type

[**GroupUserList**](GroupUserList.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | List of users with access to this group. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_group_visibility**
> VisibilityInfo get_group_visibility(group_id)

Gets the visibility of this group.

### Example

* Bearer Authentication (BearerAuth):

```python
import opal_security
from opal_security.models.visibility_info import VisibilityInfo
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
    api_instance = opal_security.GroupsApi(api_client)
    group_id = UUID('4baf8423-db0a-4037-a4cf-f79c60cb67a5') # UUID | The ID of the group.

    try:
        api_response = api_instance.get_group_visibility(group_id)
        print("The response of GroupsApi->get_group_visibility:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling GroupsApi->get_group_visibility: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **group_id** | **UUID**| The ID of the group. | 

### Return type

[**VisibilityInfo**](VisibilityInfo.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The visibility info of this group. |  -  |
**403** | The caller is not authorized to view this group&#39;s visibility. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_group_visible_to_user**
> UserVisibilityCheck get_group_visible_to_user(group_id, user_id)

Checks whether a user can see this group, as shown in the Opal UI for that user. Checking another user requires an Opal admin or a custom role with the CHECK_VISIBILITY permission; a caller can always check their own visibility, in which case an entity they cannot see is reported as not found.

### Example

* Bearer Authentication (BearerAuth):

```python
import opal_security
from opal_security.models.user_visibility_check import UserVisibilityCheck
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
    api_instance = opal_security.GroupsApi(api_client)
    group_id = UUID('4baf8423-db0a-4037-a4cf-f79c60cb67a5') # UUID | The ID of the group.
    user_id = UUID('f92aa855-cea9-4814-b9d8-f2a60d3e4a06') # UUID | The ID of the user whose visibility is being checked.

    try:
        api_response = api_instance.get_group_visible_to_user(group_id, user_id)
        print("The response of GroupsApi->get_group_visible_to_user:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling GroupsApi->get_group_visible_to_user: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **group_id** | **UUID**| The ID of the group. | 
 **user_id** | **UUID**| The ID of the user whose visibility is being checked. | 

### Return type

[**UserVisibilityCheck**](UserVisibilityCheck.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Whether the user can see this group, and why. |  -  |
**403** | The caller is checking another user and is not an Opal admin or holder of the CHECK_VISIBILITY permission. |  -  |
**404** | The group or the user was not found. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_groups**
> PaginatedGroupsList get_groups(cursor=cursor, page_size=page_size, group_type_filter=group_type_filter, group_ids=group_ids, group_name=group_name, group_name_match=group_name_match, remote_id=remote_id, tag_ids=tag_ids, requestable=requestable, app_id=app_id, requestable_by_user_id=requestable_by_user_id)

Get groups

Returns a list of groups for your organization.

### Example

* Bearer Authentication (BearerAuth):

```python
import opal_security
from opal_security.models.group_type_enum import GroupTypeEnum
from opal_security.models.name_match_type import NameMatchType
from opal_security.models.paginated_groups_list import PaginatedGroupsList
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
    api_instance = opal_security.GroupsApi(api_client)
    cursor = 'cD0yMDIxLTAxLTA2KzAzJTNBMjQlM0E1My40MzQzMjYlMkIwMCUzQTAw' # str | The pagination cursor value. (optional)
    page_size = 200 # int | Number of results to return per page. Default is 200. (optional)
    group_type_filter = opal_security.GroupTypeEnum() # GroupTypeEnum | The group type to filter by. Required when remote_id is provided. (optional)
    group_ids = [["4baf8423-db0a-4037-a4cf-f79c60cb67a5","1b978423-db0a-4037-a4cf-f79c60cb67b3"]] # List[UUID] | The group ids to filter by. (optional)
    group_name = 'example-name' # str | Filter groups by name. Matches against both `name` and `remote_name`. Matching is case-insensitive. Use `group_name_match` to choose the match type; when omitted, CONTAINS (substring) is used. (optional)
    group_name_match = opal_security.NameMatchType() # NameMatchType | How to apply `group_name`. Requires `group_name` to be set. Defaults to CONTAINS when `group_name` is provided without this parameter. (optional)
    remote_id = 'remote_id_example' # str | Filter groups by their remote id. Returns groups whose remote id matches the provided value exactly. Requires group_type_filter. Remote ids are only unique within a connection, so groups from different connections can share a remote id and more than one group may be returned. Unmanaged groups are not returned. (optional)
    tag_ids = None # List[UUID] | The IDs of the tags to filter by. Returns only groups that have any of these tags applied. (optional)
    requestable = true # bool | If true, only return groups that allow access requests. Does not check whether the caller is permitted to request the group. (optional)
    app_id = UUID('f454d283-ca87-4a8a-bdbb-df212eca5353') # UUID | Only return groups that belong to this app. (optional)
    requestable_by_user_id = UUID('29827fb8-f2dd-4e80-9576-28e31e9934ac') # UUID | Only return groups this user can request at one or more access levels, using the same evaluation as `GET /groups/{group_id}/requestable/users/{user_id}`. Filtering for another user requires an Opal admin or a custom role with the CHECK_REQUESTABILITY permission. The response is always filtered by the caller's own READ visibility, so a non-admin CHECK_REQUESTABILITY holder sees the intersection of groups they can read and groups the target user can request. Filtering for yourself needs no permission.  (optional)

    try:
        # Get groups
        api_response = api_instance.get_groups(cursor=cursor, page_size=page_size, group_type_filter=group_type_filter, group_ids=group_ids, group_name=group_name, group_name_match=group_name_match, remote_id=remote_id, tag_ids=tag_ids, requestable=requestable, app_id=app_id, requestable_by_user_id=requestable_by_user_id)
        print("The response of GroupsApi->get_groups:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling GroupsApi->get_groups: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **cursor** | **str**| The pagination cursor value. | [optional] 
 **page_size** | **int**| Number of results to return per page. Default is 200. | [optional] 
 **group_type_filter** | [**GroupTypeEnum**](.md)| The group type to filter by. Required when remote_id is provided. | [optional] 
 **group_ids** | [**List[UUID]**](UUID.md)| The group ids to filter by. | [optional] 
 **group_name** | **str**| Filter groups by name. Matches against both &#x60;name&#x60; and &#x60;remote_name&#x60;. Matching is case-insensitive. Use &#x60;group_name_match&#x60; to choose the match type; when omitted, CONTAINS (substring) is used. | [optional] 
 **group_name_match** | [**NameMatchType**](.md)| How to apply &#x60;group_name&#x60;. Requires &#x60;group_name&#x60; to be set. Defaults to CONTAINS when &#x60;group_name&#x60; is provided without this parameter. | [optional] 
 **remote_id** | **str**| Filter groups by their remote id. Returns groups whose remote id matches the provided value exactly. Requires group_type_filter. Remote ids are only unique within a connection, so groups from different connections can share a remote id and more than one group may be returned. Unmanaged groups are not returned. | [optional] 
 **tag_ids** | [**List[UUID]**](UUID.md)| The IDs of the tags to filter by. Returns only groups that have any of these tags applied. | [optional] 
 **requestable** | **bool**| If true, only return groups that allow access requests. Does not check whether the caller is permitted to request the group. | [optional] 
 **app_id** | **UUID**| Only return groups that belong to this app. | [optional] 
 **requestable_by_user_id** | **UUID**| Only return groups this user can request at one or more access levels, using the same evaluation as &#x60;GET /groups/{group_id}/requestable/users/{user_id}&#x60;. Filtering for another user requires an Opal admin or a custom role with the CHECK_REQUESTABILITY permission. The response is always filtered by the caller&#39;s own READ visibility, so a non-admin CHECK_REQUESTABILITY holder sees the intersection of groups they can read and groups the target user can request. Filtering for yourself needs no permission.  | [optional] 

### Return type

[**PaginatedGroupsList**](PaginatedGroupsList.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | One page worth groups associated with your organization. |  -  |
**403** | requestable_by_user_id is another user and the caller is not an Opal admin or holder of the CHECK_REQUESTABILITY permission. |  -  |
**404** | The requestable_by_user_id user was not found. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_user_groups**
> GroupUserList get_user_groups(user_id, cursor=cursor, page_size=page_size)

Returns all groups that the user is a member of.

### Example

* Bearer Authentication (BearerAuth):

```python
import opal_security
from opal_security.models.group_user_list import GroupUserList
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
    api_instance = opal_security.GroupsApi(api_client)
    user_id = UUID('1b978423-db0a-4037-a4cf-f79c60cb67b3') # UUID | The ID of the user whose groups to return.
    cursor = 'cD0yMDIxLTAxLTA2KzAzJTNBMjQlM0E1My40MzQzMjYlMkIwMCUzQTAw' # str | The pagination cursor value. (optional)
    page_size = 200 # int | Number of results to return per page. Default is 200. (optional)

    try:
        api_response = api_instance.get_user_groups(user_id, cursor=cursor, page_size=page_size)
        print("The response of GroupsApi->get_user_groups:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling GroupsApi->get_user_groups: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **user_id** | **UUID**| The ID of the user whose groups to return. | 
 **cursor** | **str**| The pagination cursor value. | [optional] 
 **page_size** | **int**| Number of results to return per page. Default is 200. | [optional] 

### Return type

[**GroupUserList**](GroupUserList.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The groups that the user is a member of. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **patch_group_custom_attributes**
> CustomAttributesList patch_group_custom_attributes(group_id, custom_attributes_list)

Upserts specific custom attributes on a group, leaving all other existing attributes untouched. For each key in the request body, the existing value (if any) is replaced. Keys not present in the request body are not modified.

### Example

* Bearer Authentication (BearerAuth):

```python
import opal_security
from opal_security.models.custom_attributes_list import CustomAttributesList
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
    api_instance = opal_security.GroupsApi(api_client)
    group_id = UUID('4baf8423-db0a-4037-a4cf-f79c60cb67b5') # UUID | The ID of the group whose custom attributes to upsert.
    custom_attributes_list = opal_security.CustomAttributesList() # CustomAttributesList | 

    try:
        api_response = api_instance.patch_group_custom_attributes(group_id, custom_attributes_list)
        print("The response of GroupsApi->patch_group_custom_attributes:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling GroupsApi->patch_group_custom_attributes: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **group_id** | **UUID**| The ID of the group whose custom attributes to upsert. | 
 **custom_attributes_list** | [**CustomAttributesList**](CustomAttributesList.md)|  | 

### Return type

[**CustomAttributesList**](CustomAttributesList.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The full list of custom attributes for the group after the upsert. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **remove_group_containing_group**
> remove_group_containing_group(group_id, containing_group_id, access_level_remote_id=access_level_remote_id)

Removes a containing group from a group.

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
    api_instance = opal_security.GroupsApi(api_client)
    group_id = UUID('4baf8423-db0a-4037-a4cf-f79c60cb67a5') # UUID | The ID of the member group to remove.
    containing_group_id = UUID('4baf8423-db0a-4037-a4cf-f79c60cb67a5') # UUID | The ID of the containing group.
    access_level_remote_id = 'arn:aws:iam::590304332660:role/AdministratorAccess' # str | The remote ID of the member group's access level to filter by. (optional)

    try:
        api_instance.remove_group_containing_group(group_id, containing_group_id, access_level_remote_id=access_level_remote_id)
    except Exception as e:
        print("Exception when calling GroupsApi->remove_group_containing_group: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **group_id** | **UUID**| The ID of the member group to remove. | 
 **containing_group_id** | **UUID**| The ID of the containing group. | 
 **access_level_remote_id** | **str**| The remote ID of the member group&#39;s access level to filter by. | [optional] 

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
**204** | The member group was successfully removed from the containing group. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **set_group_break_glass_users**
> UserIDList set_group_break_glass_users(group_id, user_id_list)

Sets the list of break glass users for a group, replacing the existing list. Pass an empty list to remove all break glass users.

### Example

* Bearer Authentication (BearerAuth):

```python
import opal_security
from opal_security.models.user_id_list import UserIDList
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
    api_instance = opal_security.GroupsApi(api_client)
    group_id = UUID('4baf8423-db0a-4037-a4cf-f79c60cb67a5') # UUID | The ID of the group.
    user_id_list = opal_security.UserIDList() # UserIDList | 

    try:
        api_response = api_instance.set_group_break_glass_users(group_id, user_id_list)
        print("The response of GroupsApi->set_group_break_glass_users:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling GroupsApi->set_group_break_glass_users: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **group_id** | **UUID**| The ID of the group. | 
 **user_id_list** | [**UserIDList**](UserIDList.md)|  | 

### Return type

[**UserIDList**](UserIDList.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The updated break glass user IDs for the group. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **set_group_custom_attributes**
> CustomAttributesList set_group_custom_attributes(group_id, custom_attributes_list)

Sets the custom attributes on a group, replacing all existing attributes. Pass an empty `custom_attributes` array to clear all attributes.

### Example

* Bearer Authentication (BearerAuth):

```python
import opal_security
from opal_security.models.custom_attributes_list import CustomAttributesList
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
    api_instance = opal_security.GroupsApi(api_client)
    group_id = UUID('1b978423-db0a-4037-a4cf-f79c60cb67b3') # UUID | The ID of the group whose custom attributes to set.
    custom_attributes_list = opal_security.CustomAttributesList() # CustomAttributesList | 

    try:
        api_response = api_instance.set_group_custom_attributes(group_id, custom_attributes_list)
        print("The response of GroupsApi->set_group_custom_attributes:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling GroupsApi->set_group_custom_attributes: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **group_id** | **UUID**| The ID of the group whose custom attributes to set. | 
 **custom_attributes_list** | [**CustomAttributesList**](CustomAttributesList.md)|  | 

### Return type

[**CustomAttributesList**](CustomAttributesList.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The updated list of custom attributes for the group. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **set_group_message_channels**
> List[UUID] set_group_message_channels(group_id, message_channel_id_list)

Sets the list of audit message channels attached to a group.

### Example

* Bearer Authentication (BearerAuth):

```python
import opal_security
from opal_security.models.message_channel_id_list import MessageChannelIDList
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
    api_instance = opal_security.GroupsApi(api_client)
    group_id = UUID('4baf8423-db0a-4037-a4cf-f79c60cb67a5') # UUID | The ID of the group.
    message_channel_id_list = opal_security.MessageChannelIDList() # MessageChannelIDList | 

    try:
        api_response = api_instance.set_group_message_channels(group_id, message_channel_id_list)
        print("The response of GroupsApi->set_group_message_channels:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling GroupsApi->set_group_message_channels: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **group_id** | **UUID**| The ID of the group. | 
 **message_channel_id_list** | [**MessageChannelIDList**](MessageChannelIDList.md)|  | 

### Return type

**List[UUID]**

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The updated audit message channel IDs for the group. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **set_group_on_call_schedules**
> List[UUID] set_group_on_call_schedules(group_id, on_call_schedule_id_list)

Sets the list of on call schedules attached to a group.

### Example

* Bearer Authentication (BearerAuth):

```python
import opal_security
from opal_security.models.on_call_schedule_id_list import OnCallScheduleIDList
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
    api_instance = opal_security.GroupsApi(api_client)
    group_id = UUID('4baf8423-db0a-4037-a4cf-f79c60cb67a5') # UUID | The ID of the group.
    on_call_schedule_id_list = opal_security.OnCallScheduleIDList() # OnCallScheduleIDList | 

    try:
        api_response = api_instance.set_group_on_call_schedules(group_id, on_call_schedule_id_list)
        print("The response of GroupsApi->set_group_on_call_schedules:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling GroupsApi->set_group_on_call_schedules: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **group_id** | **UUID**| The ID of the group. | 
 **on_call_schedule_id_list** | [**OnCallScheduleIDList**](OnCallScheduleIDList.md)|  | 

### Return type

**List[UUID]**

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The updated on call schedule IDs for the group. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **set_group_resources**
> set_group_resources(group_id, update_group_resources_info)

Sets the list of resources that the group gives access to.

### Example

* Bearer Authentication (BearerAuth):

```python
import opal_security
from opal_security.models.update_group_resources_info import UpdateGroupResourcesInfo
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
    api_instance = opal_security.GroupsApi(api_client)
    group_id = UUID('4baf8423-db0a-4037-a4cf-f79c60cb67a5') # UUID | The ID of the group.
    update_group_resources_info = opal_security.UpdateGroupResourcesInfo() # UpdateGroupResourcesInfo | 

    try:
        api_instance.set_group_resources(group_id, update_group_resources_info)
    except Exception as e:
        print("Exception when calling GroupsApi->set_group_resources: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **group_id** | **UUID**| The ID of the group. | 
 **update_group_resources_info** | [**UpdateGroupResourcesInfo**](UpdateGroupResourcesInfo.md)|  | 

### Return type

void (empty response body)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: Not defined

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The group resource were successfully set. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **set_group_reviewer_stages**
> List[ReviewerStage] set_group_reviewer_stages(group_id, reviewer_stage_list)

Sets the list of reviewer stages for a group.

### Example

* Bearer Authentication (BearerAuth):

```python
import opal_security
from opal_security.models.reviewer_stage import ReviewerStage
from opal_security.models.reviewer_stage_list import ReviewerStageList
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
    api_instance = opal_security.GroupsApi(api_client)
    group_id = UUID('4baf8423-db0a-4037-a4cf-f79c60cb67a5') # UUID | The ID of the group.
    reviewer_stage_list = opal_security.ReviewerStageList() # ReviewerStageList | 

    try:
        api_response = api_instance.set_group_reviewer_stages(group_id, reviewer_stage_list)
        print("The response of GroupsApi->set_group_reviewer_stages:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling GroupsApi->set_group_reviewer_stages: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **group_id** | **UUID**| The ID of the group. | 
 **reviewer_stage_list** | [**ReviewerStageList**](ReviewerStageList.md)|  | 

### Return type

[**List[ReviewerStage]**](ReviewerStage.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The updated reviewer stages for this group. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **set_group_reviewers**
> List[UUID] set_group_reviewers(group_id, reviewer_id_list)

Sets the list of reviewers for a group.

### Example

* Bearer Authentication (BearerAuth):

```python
import opal_security
from opal_security.models.reviewer_id_list import ReviewerIDList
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
    api_instance = opal_security.GroupsApi(api_client)
    group_id = UUID('4baf8423-db0a-4037-a4cf-f79c60cb67a5') # UUID | The ID of the group.
    reviewer_id_list = opal_security.ReviewerIDList() # ReviewerIDList | 

    try:
        api_response = api_instance.set_group_reviewers(group_id, reviewer_id_list)
        print("The response of GroupsApi->set_group_reviewers:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling GroupsApi->set_group_reviewers: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **group_id** | **UUID**| The ID of the group. | 
 **reviewer_id_list** | [**ReviewerIDList**](ReviewerIDList.md)|  | 

### Return type

**List[UUID]**

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The updated IDs of owners that are reviewers for this group |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **set_group_visibility**
> VisibilityInfo set_group_visibility(group_id, visibility_info)

Sets the visibility of this group.

### Example

* Bearer Authentication (BearerAuth):

```python
import opal_security
from opal_security.models.visibility_info import VisibilityInfo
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
    api_instance = opal_security.GroupsApi(api_client)
    group_id = UUID('4baf8423-db0a-4037-a4cf-f79c60cb67a5') # UUID | The ID of the group.
    visibility_info = opal_security.VisibilityInfo() # VisibilityInfo | 

    try:
        api_response = api_instance.set_group_visibility(group_id, visibility_info)
        print("The response of GroupsApi->set_group_visibility:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling GroupsApi->set_group_visibility: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **group_id** | **UUID**| The ID of the group. | 
 **visibility_info** | [**VisibilityInfo**](VisibilityInfo.md)|  | 

### Return type

[**VisibilityInfo**](VisibilityInfo.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The visibility info of this group. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **update_group_configuration_template**
> GroupConfigurationTemplate update_group_configuration_template(group_id, group_configuration_template)

Set the ID of the configuration template linked to a group

Attaches, repoints, or detaches the configuration template linked to a
group. This endpoint only manages the link (by ID) between a group and
an existing configuration template — it does not create, modify, or
delete the template itself. To manage a template's own fields (name,
description, request configurations, visibility, etc.), use the
`/configuration-templates` endpoints.

The request body is `{"configuration_template_id": "<uuid>" | null}`:

  * A `<uuid>` value links the group to the configuration template with
    that ID. If the group was previously linked to a different
    template, the group is repointed in place.
  * `null` detaches the group from its current configuration template.
    The template is deep-copied into a new private configuration with
    the same settings so the group's current behaviour is preserved,
    and the group is repointed at the fork.

The `configuration_template_id` field is required. Sending `{}` or any
body in which the field is omitted is rejected with `400`.

The call is idempotent: if the request body matches the group's current
link, no changes are made and no audit events are emitted.

This endpoint is the preferred, Terraform-friendly surface for linking
and unlinking configuration templates on groups. The equivalent
`configuration_template_id` field on `PUT /groups` remains available
but is deprecated for this purpose.


### Example

* Bearer Authentication (BearerAuth):

```python
import opal_security
from opal_security.models.group_configuration_template import GroupConfigurationTemplate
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
    api_instance = opal_security.GroupsApi(api_client)
    group_id = UUID('4baf8423-db0a-4037-a4cf-f79c60cb67a5') # UUID | The ID of the group whose configuration template link is being set.
    group_configuration_template = opal_security.GroupConfigurationTemplate() # GroupConfigurationTemplate | 

    try:
        # Set the ID of the configuration template linked to a group
        api_response = api_instance.update_group_configuration_template(group_id, group_configuration_template)
        print("The response of GroupsApi->update_group_configuration_template:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling GroupsApi->update_group_configuration_template: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **group_id** | **UUID**| The ID of the group whose configuration template link is being set. | 
 **group_configuration_template** | [**GroupConfigurationTemplate**](GroupConfigurationTemplate.md)|  | 

### Return type

[**GroupConfigurationTemplate**](GroupConfigurationTemplate.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The ID of the configuration template now linked to the group, or &#x60;null&#x60; if the group was detached. |  -  |
**400** | The request body was malformed, the required &#x60;configuration_template_id&#x60; field was omitted, or the target &#x60;configuration_template_id&#x60; does not reference a configuration template. |  -  |
**403** | The caller is not authorized to update this group. |  -  |
**404** | The group was not found. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **update_group_user**
> GroupUser update_group_user(group_id, user_id, update_group_user_request)

Updates a user's access level or duration in this group.

### Example

* Bearer Authentication (BearerAuth):

```python
import opal_security
from opal_security.models.group_user import GroupUser
from opal_security.models.update_group_user_request import UpdateGroupUserRequest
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
    api_instance = opal_security.GroupsApi(api_client)
    group_id = UUID('4baf8423-db0a-4037-a4cf-f79c60cb67a5') # UUID | The ID of the group.
    user_id = UUID('f92aa855-cea9-4814-b9d8-f2a60d3e4a06') # UUID | The ID of the user whose access is being updated.
    update_group_user_request = opal_security.UpdateGroupUserRequest() # UpdateGroupUserRequest | 

    try:
        api_response = api_instance.update_group_user(group_id, user_id, update_group_user_request)
        print("The response of GroupsApi->update_group_user:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling GroupsApi->update_group_user: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **group_id** | **UUID**| The ID of the group. | 
 **user_id** | **UUID**| The ID of the user whose access is being updated. | 
 **update_group_user_request** | [**UpdateGroupUserRequest**](UpdateGroupUserRequest.md)|  | 

### Return type

[**GroupUser**](GroupUser.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The GroupUser was successfully updated. |  -  |
**400** | The request body is invalid, or &#x60;acting_user_id&#x60; names a system or service user, or a user who is not active in the identity provider. |  -  |
**403** | The caller is not allowed to edit assignments on this group, or is not allowed to act for users. |  -  |
**404** | The group, member, or user named by &#x60;acting_user_id&#x60; was not found. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **update_groups**
> UpdateGroupInfoList update_groups(update_group_info_list)

Bulk updates a list of groups.

### Example

* Bearer Authentication (BearerAuth):

```python
import opal_security
from opal_security.models.update_group_info_list import UpdateGroupInfoList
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
    api_instance = opal_security.GroupsApi(api_client)
    update_group_info_list = opal_security.UpdateGroupInfoList() # UpdateGroupInfoList | Groups to be updated

    try:
        api_response = api_instance.update_groups(update_group_info_list)
        print("The response of GroupsApi->update_groups:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling GroupsApi->update_groups: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **update_group_info_list** | [**UpdateGroupInfoList**](UpdateGroupInfoList.md)| Groups to be updated | 

### Return type

[**UpdateGroupInfoList**](UpdateGroupInfoList.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The resulting updated group infos. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

