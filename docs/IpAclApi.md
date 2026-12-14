# opal_security.IpAclApi

All URIs are relative to *https://api.opal.dev/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**create_ip_zone**](IpAclApi.md#create_ip_zone) | **POST** /ip-zones | Create IP zone
[**delete_ip_zone**](IpAclApi.md#delete_ip_zone) | **DELETE** /ip-zones/{ip_zone_id} | Delete IP zone
[**get_ip_zone**](IpAclApi.md#get_ip_zone) | **GET** /ip-zones/{ip_zone_id} | Get IP zone
[**get_ip_zones**](IpAclApi.md#get_ip_zones) | **GET** /ip-zones | Get IP zones
[**get_ipacl_settings**](IpAclApi.md#get_ipacl_settings) | **GET** /ip-acl-settings | Get API IP allowlist settings
[**update_ip_zone**](IpAclApi.md#update_ip_zone) | **PUT** /ip-zones/{ip_zone_id} | Update IP zone
[**update_ipacl_settings**](IpAclApi.md#update_ipacl_settings) | **PUT** /ip-acl-settings | Update API IP allowlist settings


# **create_ip_zone**
> IpZone create_ip_zone(create_ip_zone_info)

Create IP zone

Creates an IP zone. While the API IP allowlist is enabled, every API token request from an IP address outside all IP zones is rejected with 403, so create zones before enabling enforcement. Admin only.

### Example

* Bearer Authentication (BearerAuth):

```python
import opal_security
from opal_security.models.create_ip_zone_info import CreateIpZoneInfo
from opal_security.models.ip_zone import IpZone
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
    api_instance = opal_security.IpAclApi(api_client)
    create_ip_zone_info = opal_security.CreateIpZoneInfo() # CreateIpZoneInfo | 

    try:
        # Create IP zone
        api_response = api_instance.create_ip_zone(create_ip_zone_info)
        print("The response of IpAclApi->create_ip_zone:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling IpAclApi->create_ip_zone: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_ip_zone_info** | [**CreateIpZoneInfo**](CreateIpZoneInfo.md)|  | 

### Return type

[**IpZone**](IpZone.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The IP zone just created. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **delete_ip_zone**
> delete_ip_zone(ip_zone_id)

Delete IP zone

Deletes an IP zone. While the API IP allowlist is enabled, API token requests from its IP addresses are then rejected with 403, including the token making this request, and only the Opal web app can restore access. Admin only.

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
    api_instance = opal_security.IpAclApi(api_client)
    ip_zone_id = UUID('4baf8423-db0a-4037-a4cf-f79c60cb67a5') # UUID | The ID of the IP zone.

    try:
        # Delete IP zone
        api_instance.delete_ip_zone(ip_zone_id)
    except Exception as e:
        print("Exception when calling IpAclApi->delete_ip_zone: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ip_zone_id** | **UUID**| The ID of the IP zone. | 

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
**200** | The IP zone was successfully deleted. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_ip_zone**
> IpZone get_ip_zone(ip_zone_id)

Get IP zone

Returns an IP zone. Admin only.

### Example

* Bearer Authentication (BearerAuth):

```python
import opal_security
from opal_security.models.ip_zone import IpZone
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
    api_instance = opal_security.IpAclApi(api_client)
    ip_zone_id = UUID('4baf8423-db0a-4037-a4cf-f79c60cb67a5') # UUID | The ID of the IP zone.

    try:
        # Get IP zone
        api_response = api_instance.get_ip_zone(ip_zone_id)
        print("The response of IpAclApi->get_ip_zone:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling IpAclApi->get_ip_zone: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ip_zone_id** | **UUID**| The ID of the IP zone. | 

### Return type

[**IpZone**](IpZone.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The requested IP zone. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_ip_zones**
> IpZoneList get_ip_zones()

Get IP zones

Returns the IP zones (named lists of allowed IP addresses or CIDR ranges) for your organization. Admin only.

### Example

* Bearer Authentication (BearerAuth):

```python
import opal_security
from opal_security.models.ip_zone_list import IpZoneList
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
    api_instance = opal_security.IpAclApi(api_client)

    try:
        # Get IP zones
        api_response = api_instance.get_ip_zones()
        print("The response of IpAclApi->get_ip_zones:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling IpAclApi->get_ip_zones: %s\n" % e)
```



### Parameters

This endpoint does not need any parameter.

### Return type

[**IpZoneList**](IpZoneList.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The IP zones for your organization. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_ipacl_settings**
> IpAclSettings get_ipacl_settings()

Get API IP allowlist settings

Returns whether the API IP allowlist is enforced for your organization.

### Example

* Bearer Authentication (BearerAuth):

```python
import opal_security
from opal_security.models.ip_acl_settings import IpAclSettings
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
    api_instance = opal_security.IpAclApi(api_client)

    try:
        # Get API IP allowlist settings
        api_response = api_instance.get_ipacl_settings()
        print("The response of IpAclApi->get_ipacl_settings:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling IpAclApi->get_ipacl_settings: %s\n" % e)
```



### Parameters

This endpoint does not need any parameter.

### Return type

[**IpAclSettings**](IpAclSettings.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The API IP allowlist settings for your organization. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **update_ip_zone**
> IpZone update_ip_zone(ip_zone_id, update_ip_zone_info)

Update IP zone

Updates an IP zone. Omitted fields are left unchanged; `ip_addresses`, when given, replaces the zone's whole list. While the API IP allowlist is enabled, removing the IP this request comes from rejects that token's later requests with 403, and only the Opal web app can restore access. Admin only.

### Example

* Bearer Authentication (BearerAuth):

```python
import opal_security
from opal_security.models.ip_zone import IpZone
from opal_security.models.update_ip_zone_info import UpdateIpZoneInfo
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
    api_instance = opal_security.IpAclApi(api_client)
    ip_zone_id = UUID('4baf8423-db0a-4037-a4cf-f79c60cb67a5') # UUID | The ID of the IP zone.
    update_ip_zone_info = opal_security.UpdateIpZoneInfo() # UpdateIpZoneInfo | 

    try:
        # Update IP zone
        api_response = api_instance.update_ip_zone(ip_zone_id, update_ip_zone_info)
        print("The response of IpAclApi->update_ip_zone:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling IpAclApi->update_ip_zone: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ip_zone_id** | **UUID**| The ID of the IP zone. | 
 **update_ip_zone_info** | [**UpdateIpZoneInfo**](UpdateIpZoneInfo.md)|  | 

### Return type

[**IpZone**](IpZone.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The updated IP zone. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **update_ipacl_settings**
> IpAclSettings update_ipacl_settings(ip_acl_settings)

Update API IP allowlist settings

Turns enforcement of the API IP allowlist on or off. Once it is on, every API token request from an IP address outside all IP zones is rejected with 403 before it reaches any endpoint, including this one with `{"enabled": false}` and every IP zone write. Enabling is refused with 400 when the calling IP address is outside every IP zone, so the call cannot lock out its own token; with Terraform, create the IP zones (including the IP Terraform runs from) before enabling enforcement. A token whose IP later falls outside every zone can only recover through the Opal web app, which the allowlist does not apply to. The update rewrites the organization's general settings as a whole, so a concurrent settings change made elsewhere can be lost. Admin only.

### Example

* Bearer Authentication (BearerAuth):

```python
import opal_security
from opal_security.models.ip_acl_settings import IpAclSettings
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
    api_instance = opal_security.IpAclApi(api_client)
    ip_acl_settings = opal_security.IpAclSettings() # IpAclSettings | 

    try:
        # Update API IP allowlist settings
        api_response = api_instance.update_ipacl_settings(ip_acl_settings)
        print("The response of IpAclApi->update_ipacl_settings:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling IpAclApi->update_ipacl_settings: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ip_acl_settings** | [**IpAclSettings**](IpAclSettings.md)|  | 

### Return type

[**IpAclSettings**](IpAclSettings.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The updated API IP allowlist settings. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

