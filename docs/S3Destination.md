# S3Destination

The Amazon S3 bucket an event stream writes to. Events are written as gzipped NDJSON objects under `<prefix>/YYYY/MM/DD/HH/`.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**bucket** | **str** | The name of the destination bucket. | 
**region** | **str** | The AWS region of the bucket. | 
**prefix** | **str** | The key prefix for written objects, without leading or trailing slashes. | 
**access_key_id** | **str** | The AWS access key ID used to write to the bucket. Optional on self-hosted deployments, which otherwise use the deployment&#39;s own AWS identity. | [optional] 
**secret_access_key** | **str** | The AWS secret access key used to write to the bucket. Always masked in responses; send the masked value back to keep the stored secret. | [optional] 

## Example

```python
from opal_security.models.s3_destination import S3Destination

# TODO update the JSON string below
json = "{}"
# create an instance of S3Destination from a JSON string
s3_destination_instance = S3Destination.from_json(json)
# print the JSON string representation of the object
print(S3Destination.to_json())

# convert the object into a dict
s3_destination_dict = s3_destination_instance.to_dict()
# create an instance of S3Destination from a dict
s3_destination_from_dict = S3Destination.from_dict(s3_destination_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


