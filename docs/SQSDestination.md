# SQSDestination

The Amazon SQS standard queue an event stream sends to. Each event is sent as one message whose body is the event's JSON.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**queue_url** | **str** | The URL of the destination queue. FIFO queues aren&#39;t supported. | 
**access_key_id** | **str** | The AWS access key ID used to send to the queue. Optional on self-hosted deployments, which otherwise use the deployment&#39;s own AWS identity. | [optional] 
**secret_access_key** | **str** | The AWS secret access key used to send to the queue. Always masked in responses; send the masked value back to keep the stored secret. | [optional] 

## Example

```python
from opal_security.models.sqs_destination import SQSDestination

# TODO update the JSON string below
json = "{}"
# create an instance of SQSDestination from a JSON string
sqs_destination_instance = SQSDestination.from_json(json)
# print the JSON string representation of the object
print(SQSDestination.to_json())

# convert the object into a dict
sqs_destination_dict = sqs_destination_instance.to_dict()
# create an instance of SQSDestination from a dict
sqs_destination_from_dict = SQSDestination.from_dict(sqs_destination_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


