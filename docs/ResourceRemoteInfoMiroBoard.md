# ResourceRemoteInfoMiroBoard

Remote info for Miro Board.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**board_id** | **str** | The board id of the Miro Board. | 

## Example

```python
from opal_security.models.resource_remote_info_miro_board import ResourceRemoteInfoMiroBoard

# TODO update the JSON string below
json = "{}"
# create an instance of ResourceRemoteInfoMiroBoard from a JSON string
resource_remote_info_miro_board_instance = ResourceRemoteInfoMiroBoard.from_json(json)
# print the JSON string representation of the object
print(ResourceRemoteInfoMiroBoard.to_json())

# convert the object into a dict
resource_remote_info_miro_board_dict = resource_remote_info_miro_board_instance.to_dict()
# create an instance of ResourceRemoteInfoMiroBoard from a dict
resource_remote_info_miro_board_from_dict = ResourceRemoteInfoMiroBoard.from_dict(resource_remote_info_miro_board_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


