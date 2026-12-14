# IpAclSettings

Settings for the API IP allowlist.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**enabled** | **bool** | Whether API token requests are restricted to the IP addresses in the organization&#39;s IP zones. | 

## Example

```python
from opal_security.models.ip_acl_settings import IpAclSettings

# TODO update the JSON string below
json = "{}"
# create an instance of IpAclSettings from a JSON string
ip_acl_settings_instance = IpAclSettings.from_json(json)
# print the JSON string representation of the object
print(IpAclSettings.to_json())

# convert the object into a dict
ip_acl_settings_dict = ip_acl_settings_instance.to_dict()
# create an instance of IpAclSettings from a dict
ip_acl_settings_from_dict = IpAclSettings.from_dict(ip_acl_settings_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


