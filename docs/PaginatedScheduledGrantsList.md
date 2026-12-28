# PaginatedScheduledGrantsList

A page of scheduled grants.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**next** | **str** | The cursor for the next page. Null when there are no more pages. | [optional] 
**results** | [**List[ScheduledGrant]**](ScheduledGrant.md) |  | 

## Example

```python
from opal_security.models.paginated_scheduled_grants_list import PaginatedScheduledGrantsList

# TODO update the JSON string below
json = "{}"
# create an instance of PaginatedScheduledGrantsList from a JSON string
paginated_scheduled_grants_list_instance = PaginatedScheduledGrantsList.from_json(json)
# print the JSON string representation of the object
print(PaginatedScheduledGrantsList.to_json())

# convert the object into a dict
paginated_scheduled_grants_list_dict = paginated_scheduled_grants_list_instance.to_dict()
# create an instance of PaginatedScheduledGrantsList from a dict
paginated_scheduled_grants_list_from_dict = PaginatedScheduledGrantsList.from_dict(paginated_scheduled_grants_list_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


