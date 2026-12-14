# opal_security.LlmSettingsApi

All URIs are relative to *https://api.opal.dev/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**delete_llm_settings**](LlmSettingsApi.md#delete_llm_settings) | **DELETE** /llm-settings | Reset LLM settings
[**get_llm_settings**](LlmSettingsApi.md#get_llm_settings) | **GET** /llm-settings | Get LLM settings
[**update_llm_settings**](LlmSettingsApi.md#update_llm_settings) | **PUT** /llm-settings | Update LLM settings


# **delete_llm_settings**
> LlmSettings delete_llm_settings()

Reset LLM settings

Resets the organization's AI Features LLM provider selection to the
default (`ANTHROPIC`) and clears `bedrock_region`. Intended for
Terraform destroy and for unselecting a provider before disconnecting
its `/llm-integrations` credential (for example, an AI gateway that
cannot be deleted while selected). Admin only. Idempotent when the
provider is already `ANTHROPIC` and no region is set.

### Example

* Bearer Authentication (BearerAuth):

```python
import opal_security
from opal_security.models.llm_settings import LlmSettings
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
    api_instance = opal_security.LlmSettingsApi(api_client)

    try:
        # Reset LLM settings
        api_response = api_instance.delete_llm_settings()
        print("The response of LlmSettingsApi->delete_llm_settings:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling LlmSettingsApi->delete_llm_settings: %s\n" % e)
```



### Parameters

This endpoint does not need any parameter.

### Return type

[**LlmSettings**](LlmSettings.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The LLM settings after reset. |  -  |
**403** | The caller is not an admin. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_llm_settings**
> LlmSettings get_llm_settings()

Get LLM settings

Returns the organization's AI Features LLM provider selection
(`provider` and optional `bedrock_region`). Admin or read-only admin.

### Example

* Bearer Authentication (BearerAuth):

```python
import opal_security
from opal_security.models.llm_settings import LlmSettings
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
    api_instance = opal_security.LlmSettingsApi(api_client)

    try:
        # Get LLM settings
        api_response = api_instance.get_llm_settings()
        print("The response of LlmSettingsApi->get_llm_settings:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling LlmSettingsApi->get_llm_settings: %s\n" % e)
```



### Parameters

This endpoint does not need any parameter.

### Return type

[**LlmSettings**](LlmSettings.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The organization&#39;s LLM settings. |  -  |
**403** | The caller is not an admin or read-only admin. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **update_llm_settings**
> LlmSettings update_llm_settings(update_llm_settings_info)

Update LLM settings

Sets which LLM path AI Features use for the organization. Choosing
`ANTHROPIC_ORG_KEY`, `BEDROCK`, or `LLM_GATEWAY` requires the matching
credential to already be connected via `/llm-integrations`. Choosing
`LLM_GATEWAY` also requires the `paladin-llm-gateway` feature.
`bedrock_region` is only allowed when `provider` is `BEDROCK` (a
non-empty value with any other provider returns 400). Omit or send an
empty string to clear it. Admin only.

### Example

* Bearer Authentication (BearerAuth):

```python
import opal_security
from opal_security.models.llm_settings import LlmSettings
from opal_security.models.update_llm_settings_info import UpdateLlmSettingsInfo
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
    api_instance = opal_security.LlmSettingsApi(api_client)
    update_llm_settings_info = opal_security.UpdateLlmSettingsInfo() # UpdateLlmSettingsInfo | 

    try:
        # Update LLM settings
        api_response = api_instance.update_llm_settings(update_llm_settings_info)
        print("The response of LlmSettingsApi->update_llm_settings:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling LlmSettingsApi->update_llm_settings: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **update_llm_settings_info** | [**UpdateLlmSettingsInfo**](UpdateLlmSettingsInfo.md)|  | 

### Return type

[**LlmSettings**](LlmSettings.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The updated LLM settings. |  -  |
**400** | The request body is invalid, or &#x60;bedrock_region&#x60; was set with a provider other than &#x60;BEDROCK&#x60;. |  -  |
**403** | The caller is not an admin. |  -  |
**422** | The selected provider is unavailable (feature flag off, or required credentials are not connected). |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

