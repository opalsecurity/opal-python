# Favorite

A group, resource, or app the user has favorited.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**entity_id** | **UUID** | The ID of the favorited group, resource, or app. | 
**entity_type** | [**FavoriteEntityTypeEnum**](FavoriteEntityTypeEnum.md) |  | 
**created_at** | **datetime** | When the entity was favorited. | 

## Example

```python
from opal_security.models.favorite import Favorite

# TODO update the JSON string below
json = "{}"
# create an instance of Favorite from a JSON string
favorite_instance = Favorite.from_json(json)
# print the JSON string representation of the object
print(Favorite.to_json())

# convert the object into a dict
favorite_dict = favorite_instance.to_dict()
# create an instance of Favorite from a dict
favorite_from_dict = Favorite.from_dict(favorite_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


