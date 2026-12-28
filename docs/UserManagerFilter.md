# UserManagerFilter

Filters USER entities by manager (`users.manager_id`). Non-users never match, in either polarity. `userIds` combine with OR; `unset` also matches users with no manager; `not` inverts the whole match. 

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**user_ids** | **List[UUID]** | Manager user IDs to match (OR). | [optional] 
**unset** | **bool** | When true, also match users with no manager. | [optional] 
**var_not** | **bool** | Invert the match within the user domain. | [optional] 

## Example

```python
from opal_security.models.user_manager_filter import UserManagerFilter

# TODO update the JSON string below
json = "{}"
# create an instance of UserManagerFilter from a JSON string
user_manager_filter_instance = UserManagerFilter.from_json(json)
# print the JSON string representation of the object
print(UserManagerFilter.to_json())

# convert the object into a dict
user_manager_filter_dict = user_manager_filter_instance.to_dict()
# create an instance of UserManagerFilter from a dict
user_manager_filter_from_dict = UserManagerFilter.from_dict(user_manager_filter_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


