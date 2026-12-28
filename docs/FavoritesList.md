# FavoritesList

A list of favorites.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**favorites** | [**List[Favorite]**](Favorite.md) |  | 

## Example

```python
from opal_security.models.favorites_list import FavoritesList

# TODO update the JSON string below
json = "{}"
# create an instance of FavoritesList from a JSON string
favorites_list_instance = FavoritesList.from_json(json)
# print the JSON string representation of the object
print(FavoritesList.to_json())

# convert the object into a dict
favorites_list_dict = favorites_list_instance.to_dict()
# create an instance of FavoritesList from a dict
favorites_list_from_dict = FavoritesList.from_dict(favorites_list_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


