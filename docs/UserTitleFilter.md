# UserTitleFilter

Filters USER entities by job title (`users.position`). Non-users never match, in either polarity. `strings` is an exact-match OR list; `unset` also matches users with no title; `not` inverts the whole match. 

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**strings** | **List[str]** | Exact job titles to match (OR). | [optional] 
**unset** | **bool** | When true, also match users with no job title. | [optional] 
**var_not** | **bool** | Invert the match within the user domain. | [optional] 

## Example

```python
from opal_security.models.user_title_filter import UserTitleFilter

# TODO update the JSON string below
json = "{}"
# create an instance of UserTitleFilter from a JSON string
user_title_filter_instance = UserTitleFilter.from_json(json)
# print the JSON string representation of the object
print(UserTitleFilter.to_json())

# convert the object into a dict
user_title_filter_dict = user_title_filter_instance.to_dict()
# create an instance of UserTitleFilter from a dict
user_title_filter_from_dict = UserTitleFilter.from_dict(user_title_filter_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


