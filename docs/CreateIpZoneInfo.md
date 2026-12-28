# CreateIpZoneInfo

Information needed to create an IP zone.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** | The name of the IP zone. | 
**description** | **str** | A description of the IP zone. | [optional] 
**ip_addresses** | **List[str]** | The IP addresses or CIDR ranges to allow. At least one is required. | 

## Example

```python
from opal_security.models.create_ip_zone_info import CreateIpZoneInfo

# TODO update the JSON string below
json = "{}"
# create an instance of CreateIpZoneInfo from a JSON string
create_ip_zone_info_instance = CreateIpZoneInfo.from_json(json)
# print the JSON string representation of the object
print(CreateIpZoneInfo.to_json())

# convert the object into a dict
create_ip_zone_info_dict = create_ip_zone_info_instance.to_dict()
# create an instance of CreateIpZoneInfo from a dict
create_ip_zone_info_from_dict = CreateIpZoneInfo.from_dict(create_ip_zone_info_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


