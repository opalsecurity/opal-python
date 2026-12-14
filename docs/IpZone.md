# IpZone

A named list of IP addresses or CIDR ranges allowed to use API tokens while the API IP allowlist is enabled.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ip_zone_id** | **UUID** | The ID of the IP zone. | 
**name** | **str** | The name of the IP zone. | 
**description** | **str** | A description of the IP zone. | [optional] 
**ip_addresses** | **List[str]** | The IP addresses or CIDR ranges in the IP zone. | 
**created_by_user_id** | **UUID** | The ID of the user that created the IP zone. | 
**created_at** | **datetime** | The date the IP zone was created. | 
**updated_at** | **datetime** | The date the IP zone was last updated. | 

## Example

```python
from opal_security.models.ip_zone import IpZone

# TODO update the JSON string below
json = "{}"
# create an instance of IpZone from a JSON string
ip_zone_instance = IpZone.from_json(json)
# print the JSON string representation of the object
print(IpZone.to_json())

# convert the object into a dict
ip_zone_dict = ip_zone_instance.to_dict()
# create an instance of IpZone from a dict
ip_zone_from_dict = IpZone.from_dict(ip_zone_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


