# UpdateIpZoneInfo

Information needed to update an IP zone. Omitted fields are left unchanged.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** | The new name of the IP zone. | [optional] 
**description** | **str** | The new description of the IP zone. | [optional] 
**ip_addresses** | **List[str]** | The IP addresses or CIDR ranges to allow, replacing the current list. At least one is required. | [optional] 

## Example

```python
from opal_security.models.update_ip_zone_info import UpdateIpZoneInfo

# TODO update the JSON string below
json = "{}"
# create an instance of UpdateIpZoneInfo from a JSON string
update_ip_zone_info_instance = UpdateIpZoneInfo.from_json(json)
# print the JSON string representation of the object
print(UpdateIpZoneInfo.to_json())

# convert the object into a dict
update_ip_zone_info_dict = update_ip_zone_info_instance.to_dict()
# create an instance of UpdateIpZoneInfo from a dict
update_ip_zone_info_from_dict = UpdateIpZoneInfo.from_dict(update_ip_zone_info_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


