# opal_security.FavoritesApi

All URIs are relative to *https://api.opal.dev/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**create_favorite**](FavoritesApi.md#create_favorite) | **POST** /favorites | Add favorite
[**delete_favorite**](FavoritesApi.md#delete_favorite) | **DELETE** /favorites/{entity_id} | Remove favorite
[**get_favorites**](FavoritesApi.md#get_favorites) | **GET** /favorites | Get favorites


# **create_favorite**
> Favorite create_favorite(create_favorite_info)

Add favorite

Adds a group, resource, or app to the favorites of the user who owns the API token.

### Example

* Bearer Authentication (BearerAuth):

```python
import opal_security
from opal_security.models.create_favorite_info import CreateFavoriteInfo
from opal_security.models.favorite import Favorite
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
    api_instance = opal_security.FavoritesApi(api_client)
    create_favorite_info = opal_security.CreateFavoriteInfo() # CreateFavoriteInfo | 

    try:
        # Add favorite
        api_response = api_instance.create_favorite(create_favorite_info)
        print("The response of FavoritesApi->create_favorite:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling FavoritesApi->create_favorite: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_favorite_info** | [**CreateFavoriteInfo**](CreateFavoriteInfo.md)|  | 

### Return type

[**Favorite**](Favorite.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The favorite just added. |  -  |
**400** | The input is invalid, or the entity type can&#39;t be favorited. |  -  |
**404** | The entity was not found. |  -  |
**409** | The entity is already a favorite. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **delete_favorite**
> delete_favorite(entity_id)

Remove favorite

Removes a group, resource, or app from the favorites of the user who owns the API token.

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
    api_instance = opal_security.FavoritesApi(api_client)
    entity_id = UUID('1b978423-db0a-4037-a4cf-f79c60cb67b3') # UUID | The ID of the favorited group, resource, or app.

    try:
        # Remove favorite
        api_instance.delete_favorite(entity_id)
    except Exception as e:
        print("Exception when calling FavoritesApi->delete_favorite: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **entity_id** | **UUID**| The ID of the favorited group, resource, or app. | 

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
**200** | The favorite was removed. |  -  |
**404** | The entity is not a favorite. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_favorites**
> FavoritesList get_favorites()

Get favorites

Returns the favorited groups, resources, and apps of the user who owns the API token, most recent first.

### Example

* Bearer Authentication (BearerAuth):

```python
import opal_security
from opal_security.models.favorites_list import FavoritesList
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
    api_instance = opal_security.FavoritesApi(api_client)

    try:
        # Get favorites
        api_response = api_instance.get_favorites()
        print("The response of FavoritesApi->get_favorites:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling FavoritesApi->get_favorites: %s\n" % e)
```



### Parameters

This endpoint does not need any parameter.

### Return type

[**FavoritesList**](FavoritesList.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The token owner&#39;s favorites. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

