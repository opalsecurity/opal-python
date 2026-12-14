# UserTeamFilter

Filters USER entities by team attribute (`users.team_attr`). Non-users never match, in either polarity. `strings` is an exact-match OR list; `unset` also matches users with no team; `not` inverts the whole match. 

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**strings** | **List[str]** | Exact team names to match (OR). | [optional] 
**unset** | **bool** | When true, also match users with no team. | [optional] 
**var_not** | **bool** | Invert the match within the user domain. | [optional] 

## Example

```python
from opal_security.models.user_team_filter import UserTeamFilter

# TODO update the JSON string below
json = "{}"
# create an instance of UserTeamFilter from a JSON string
user_team_filter_instance = UserTeamFilter.from_json(json)
# print the JSON string representation of the object
print(UserTeamFilter.to_json())

# convert the object into a dict
user_team_filter_dict = user_team_filter_instance.to_dict()
# create an instance of UserTeamFilter from a dict
user_team_filter_from_dict = UserTeamFilter.from_dict(user_team_filter_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


