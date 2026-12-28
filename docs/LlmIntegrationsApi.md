# opal_security.LlmIntegrationsApi

All URIs are relative to *https://api.opal.dev/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**create_llm_integration**](LlmIntegrationsApi.md#create_llm_integration) | **POST** /llm-integrations | Create an LLM integration
[**delete_llm_integration**](LlmIntegrationsApi.md#delete_llm_integration) | **DELETE** /llm-integrations/{llm_integration_id} | Delete an LLM integration
[**get_llm_integration**](LlmIntegrationsApi.md#get_llm_integration) | **GET** /llm-integrations/{llm_integration_id} | Get an LLM integration
[**get_llm_integrations**](LlmIntegrationsApi.md#get_llm_integrations) | **GET** /llm-integrations | List LLM integrations
[**update_llm_integration**](LlmIntegrationsApi.md#update_llm_integration) | **PATCH** /llm-integrations/{llm_integration_id} | Update an LLM integration


# **create_llm_integration**
> LlmIntegration create_llm_integration(create_llm_integration_info)

Create an LLM integration

Connects org-level AI provider credentials. At most one integration of each
`type` is allowed; creating a second returns 409. `api_key` is write-only and
never returned. For `LLM_GATEWAY`, `gateway.base_url` is required and the
gateway is capability-checked before it is saved. Admin only.

### Example

* Bearer Authentication (BearerAuth):

```python
import opal_security
from opal_security.models.create_llm_integration_info import CreateLlmIntegrationInfo
from opal_security.models.llm_integration import LlmIntegration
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
    api_instance = opal_security.LlmIntegrationsApi(api_client)
    create_llm_integration_info = opal_security.CreateLlmIntegrationInfo() # CreateLlmIntegrationInfo | 

    try:
        # Create an LLM integration
        api_response = api_instance.create_llm_integration(create_llm_integration_info)
        print("The response of LlmIntegrationsApi->create_llm_integration:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling LlmIntegrationsApi->create_llm_integration: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_llm_integration_info** | [**CreateLlmIntegrationInfo**](CreateLlmIntegrationInfo.md)|  | 

### Return type

[**LlmIntegration**](LlmIntegration.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The created LLM integration. |  -  |
**400** | The create input is invalid. |  -  |
**403** | The caller is not an admin. |  -  |
**409** | An LLM integration of this type already exists. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **delete_llm_integration**
> delete_llm_integration(llm_integration_id)

Delete an LLM integration

Disconnects the org AI provider credentials. Admin only. Returns 422 when
disconnecting an `LLM_GATEWAY` that is still selected as the org LLM provider.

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
    api_instance = opal_security.LlmIntegrationsApi(api_client)
    llm_integration_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | The ID of the LLM integration.

    try:
        # Delete an LLM integration
        api_instance.delete_llm_integration(llm_integration_id)
    except Exception as e:
        print("Exception when calling LlmIntegrationsApi->delete_llm_integration: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **llm_integration_id** | **UUID**| The ID of the LLM integration. | 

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
**200** | The LLM integration was deleted. |  -  |
**403** | The caller is not an admin. |  -  |
**404** | The LLM integration was not found. |  -  |
**422** | The LLM gateway cannot be disconnected while it is the org&#39;s selected LLM provider. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_llm_integration**
> LlmIntegration get_llm_integration(llm_integration_id)

Get an LLM integration

Returns one org AI provider credential integration by ID. Secret values are
never returned. Admin or read-only admin.

### Example

* Bearer Authentication (BearerAuth):

```python
import opal_security
from opal_security.models.llm_integration import LlmIntegration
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
    api_instance = opal_security.LlmIntegrationsApi(api_client)
    llm_integration_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | The ID of the LLM integration.

    try:
        # Get an LLM integration
        api_response = api_instance.get_llm_integration(llm_integration_id)
        print("The response of LlmIntegrationsApi->get_llm_integration:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling LlmIntegrationsApi->get_llm_integration: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **llm_integration_id** | **UUID**| The ID of the LLM integration. | 

### Return type

[**LlmIntegration**](LlmIntegration.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The LLM integration. |  -  |
**403** | The caller is not an admin or read-only admin. |  -  |
**404** | The LLM integration was not found. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_llm_integrations**
> LlmIntegrationList get_llm_integrations()

List LLM integrations

Returns the organization's AI provider credential integrations (Anthropic API,
Amazon Bedrock, and AI gateway when connected). At most one integration exists
per type. Secret values are never returned. Admin or read-only admin.

### Example

* Bearer Authentication (BearerAuth):

```python
import opal_security
from opal_security.models.llm_integration_list import LlmIntegrationList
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
    api_instance = opal_security.LlmIntegrationsApi(api_client)

    try:
        # List LLM integrations
        api_response = api_instance.get_llm_integrations()
        print("The response of LlmIntegrationsApi->get_llm_integrations:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling LlmIntegrationsApi->get_llm_integrations: %s\n" % e)
```



### Parameters

This endpoint does not need any parameter.

### Return type

[**LlmIntegrationList**](LlmIntegrationList.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The organization&#39;s LLM integrations. |  -  |
**403** | The caller is not an admin or read-only admin. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **update_llm_integration**
> LlmIntegration update_llm_integration(llm_integration_id, update_llm_integration_info)

Update an LLM integration

Rotates credentials or updates non-secret fields on an existing LLM
integration. Omit `api_key` to leave the existing key unchanged. Changing
`gateway.base_url` requires `api_key` in the same request; stored headers
are dropped unless `gateway.headers` is also sent. Admin only.

### Example

* Bearer Authentication (BearerAuth):

```python
import opal_security
from opal_security.models.llm_integration import LlmIntegration
from opal_security.models.update_llm_integration_info import UpdateLlmIntegrationInfo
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
    api_instance = opal_security.LlmIntegrationsApi(api_client)
    llm_integration_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | The ID of the LLM integration.
    update_llm_integration_info = opal_security.UpdateLlmIntegrationInfo() # UpdateLlmIntegrationInfo | 

    try:
        # Update an LLM integration
        api_response = api_instance.update_llm_integration(llm_integration_id, update_llm_integration_info)
        print("The response of LlmIntegrationsApi->update_llm_integration:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling LlmIntegrationsApi->update_llm_integration: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **llm_integration_id** | **UUID**| The ID of the LLM integration. | 
 **update_llm_integration_info** | [**UpdateLlmIntegrationInfo**](UpdateLlmIntegrationInfo.md)|  | 

### Return type

[**LlmIntegration**](LlmIntegration.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The updated LLM integration. |  -  |
**400** | The update input is invalid. |  -  |
**403** | The caller is not an admin. |  -  |
**404** | The LLM integration was not found. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

