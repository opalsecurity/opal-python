# IpZoneList

A list of IP zones.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ip_zones** | [**List[IpZone]**](IpZone.md) |  | 

## Example

```python
from opal_security.models.ip_zone_list import IpZoneList

# TODO update the JSON string below
json = "{}"
# create an instance of IpZoneList from a JSON string
ip_zone_list_instance = IpZoneList.from_json(json)
# print the JSON string representation of the object
print(IpZoneList.to_json())

# convert the object into a dict
ip_zone_list_dict = ip_zone_list_instance.to_dict()
# create an instance of IpZoneList from a dict
ip_zone_list_from_dict = IpZoneList.from_dict(ip_zone_list_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


