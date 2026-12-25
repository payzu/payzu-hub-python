# InternalTransferList


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**data** | [**List[InternalTransfer]**](InternalTransfer.md) | Transferências enviadas e recebidas, da mais recente para a mais antiga. | 
**next_cursor** | **str** | Cursor da próxima página. Ausente na última página. | [optional] 

## Example

```python
from payzu_hub.models.internal_transfer_list import InternalTransferList

# TODO update the JSON string below
json = "{}"
# create an instance of InternalTransferList from a JSON string
internal_transfer_list_instance = InternalTransferList.from_json(json)
# print the JSON string representation of the object
print(InternalTransferList.to_json())

# convert the object into a dict
internal_transfer_list_dict = internal_transfer_list_instance.to_dict()
# create an instance of InternalTransferList from a dict
internal_transfer_list_from_dict = InternalTransferList.from_dict(internal_transfer_list_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


