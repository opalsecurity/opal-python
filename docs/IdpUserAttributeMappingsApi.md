# opal_security.IdpUserAttributeMappingsApi

All URIs are relative to *https://api.opal.dev/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**create_idp_user_attribute_mapping**](IdpUserAttributeMappingsApi.md#create_idp_user_attribute_mapping) | **POST** /apps/{app_id}/user-attribute-mappings | Create IDP user attribute mapping
[**delete_idp_user_attribute_mapping**](IdpUserAttributeMappingsApi.md#delete_idp_user_attribute_mapping) | **DELETE** /apps/{app_id}/user-attribute-mappings/{mapping_id} | Delete IDP user attribute mapping
[**get_idp_user_attribute_mapping**](IdpUserAttributeMappingsApi.md#get_idp_user_attribute_mapping) | **GET** /apps/{app_id}/user-attribute-mappings/{mapping_id} | Get IDP user attribute mapping
[**get_idp_user_attribute_mappings**](IdpUserAttributeMappingsApi.md#get_idp_user_attribute_mappings) | **GET** /apps/{app_id}/user-attribute-mappings | List IDP user attribute mappings


# **create_idp_user_attribute_mapping**
> IdpUserAttributeMapping create_idp_user_attribute_mapping(app_id, create_idp_user_attribute_mapping_info)

Create IDP user attribute mapping

Creates an `IdpUserAttributeMapping` for an identity provider or HRIS app.
Requires an admin token. The mapping takes effect on the app's next sync.

### Example

* Bearer Authentication (BearerAuth):

```python
import opal_security
from opal_security.models.create_idp_user_attribute_mapping_info import CreateIdpUserAttributeMappingInfo
from opal_security.models.idp_user_attribute_mapping import IdpUserAttributeMapping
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
    api_instance = opal_security.IdpUserAttributeMappingsApi(api_client)
    app_id = UUID('32acc112-21ff-4669-91c2-21e27683eaa1') # UUID | The ID of the identity provider or HRIS app.
    create_idp_user_attribute_mapping_info = opal_security.CreateIdpUserAttributeMappingInfo() # CreateIdpUserAttributeMappingInfo | 

    try:
        # Create IDP user attribute mapping
        api_response = api_instance.create_idp_user_attribute_mapping(app_id, create_idp_user_attribute_mapping_info)
        print("The response of IdpUserAttributeMappingsApi->create_idp_user_attribute_mapping:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling IdpUserAttributeMappingsApi->create_idp_user_attribute_mapping: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **app_id** | **UUID**| The ID of the identity provider or HRIS app. | 
 **create_idp_user_attribute_mapping_info** | [**CreateIdpUserAttributeMappingInfo**](CreateIdpUserAttributeMappingInfo.md)|  | 

### Return type

[**IdpUserAttributeMapping**](IdpUserAttributeMapping.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | The created user attribute mapping. |  -  |
**400** | The request body is invalid, for example &#x60;key&#x60; is blank after trimming whitespace or longer than 255 characters. |  -  |
**403** | The caller is not an admin. |  -  |
**404** | The app does not exist or is not an identity provider or HRIS app. |  -  |
**409** | The mapping already exists, or the app already maps another attribute to a &#x60;use_as&#x60; that allows only one mapping (every value except &#x60;CUSTOM&#x60; and &#x60;SECONDARY_EMAIL&#x60;). |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **delete_idp_user_attribute_mapping**
> delete_idp_user_attribute_mapping(app_id, mapping_id)

Delete IDP user attribute mapping

Deletes an `IdpUserAttributeMapping`. Requires an admin token. This also removes
every user tag this app imported whose tag key equals the mapping's `key`,
whatever the mapping's `use_as`.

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
    api_instance = opal_security.IdpUserAttributeMappingsApi(api_client)
    app_id = UUID('32acc112-21ff-4669-91c2-21e27683eaa1') # UUID | The ID of the identity provider or HRIS app.
    mapping_id = UUID('1b978423-db0a-4037-a4cf-f79c60cb67b3') # UUID | The ID of the user attribute mapping.

    try:
        # Delete IDP user attribute mapping
        api_instance.delete_idp_user_attribute_mapping(app_id, mapping_id)
    except Exception as e:
        print("Exception when calling IdpUserAttributeMappingsApi->delete_idp_user_attribute_mapping: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **app_id** | **UUID**| The ID of the identity provider or HRIS app. | 
 **mapping_id** | **UUID**| The ID of the user attribute mapping. | 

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
**204** | The user attribute mapping was deleted. |  -  |
**403** | The caller is not an admin. |  -  |
**404** | The app or the mapping does not exist. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_idp_user_attribute_mapping**
> IdpUserAttributeMapping get_idp_user_attribute_mapping(app_id, mapping_id)

Get IDP user attribute mapping

Returns an `IdpUserAttributeMapping`.

### Example

* Bearer Authentication (BearerAuth):

```python
import opal_security
from opal_security.models.idp_user_attribute_mapping import IdpUserAttributeMapping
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
    api_instance = opal_security.IdpUserAttributeMappingsApi(api_client)
    app_id = UUID('32acc112-21ff-4669-91c2-21e27683eaa1') # UUID | The ID of the identity provider or HRIS app.
    mapping_id = UUID('1b978423-db0a-4037-a4cf-f79c60cb67b3') # UUID | The ID of the user attribute mapping.

    try:
        # Get IDP user attribute mapping
        api_response = api_instance.get_idp_user_attribute_mapping(app_id, mapping_id)
        print("The response of IdpUserAttributeMappingsApi->get_idp_user_attribute_mapping:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling IdpUserAttributeMappingsApi->get_idp_user_attribute_mapping: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **app_id** | **UUID**| The ID of the identity provider or HRIS app. | 
 **mapping_id** | **UUID**| The ID of the user attribute mapping. | 

### Return type

[**IdpUserAttributeMapping**](IdpUserAttributeMapping.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The requested user attribute mapping. |  -  |
**404** | The app or the mapping does not exist. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_idp_user_attribute_mappings**
> IdpUserAttributeMappingList get_idp_user_attribute_mappings(app_id)

List IDP user attribute mappings

Returns the `IdpUserAttributeMapping` objects of an identity provider or HRIS app.
Each mapping tells Opal which attribute to import from the app on sync and which
Opal user field to store it in.

### Example

* Bearer Authentication (BearerAuth):

```python
import opal_security
from opal_security.models.idp_user_attribute_mapping_list import IdpUserAttributeMappingList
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
    api_instance = opal_security.IdpUserAttributeMappingsApi(api_client)
    app_id = UUID('32acc112-21ff-4669-91c2-21e27683eaa1') # UUID | The ID of the identity provider or HRIS app.

    try:
        # List IDP user attribute mappings
        api_response = api_instance.get_idp_user_attribute_mappings(app_id)
        print("The response of IdpUserAttributeMappingsApi->get_idp_user_attribute_mappings:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling IdpUserAttributeMappingsApi->get_idp_user_attribute_mappings: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **app_id** | **UUID**| The ID of the identity provider or HRIS app. | 

### Return type

[**IdpUserAttributeMappingList**](IdpUserAttributeMappingList.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The user attribute mappings of the app. |  -  |
**404** | The app does not exist or is not an identity provider or HRIS app. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

