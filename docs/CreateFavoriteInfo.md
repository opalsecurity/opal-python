# CreateFavoriteInfo

Information needed to add a favorite.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**entity_id** | **UUID** | The ID of the group, resource, or app to favorite. | 
**entity_type** | [**FavoriteEntityTypeEnum**](FavoriteEntityTypeEnum.md) |  | 

## Example

```python
from opal_security.models.create_favorite_info import CreateFavoriteInfo

# TODO update the JSON string below
json = "{}"
# create an instance of CreateFavoriteInfo from a JSON string
create_favorite_info_instance = CreateFavoriteInfo.from_json(json)
# print the JSON string representation of the object
print(CreateFavoriteInfo.to_json())

# convert the object into a dict
create_favorite_info_dict = create_favorite_info_instance.to_dict()
# create an instance of CreateFavoriteInfo from a dict
create_favorite_info_from_dict = CreateFavoriteInfo.from_dict(create_favorite_info_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


