# WithdrawList


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**data** | [**List[WithdrawListItem]**](WithdrawListItem.md) | Saques e pagamentos de QR Code da conta, da mais recente para a mais antiga. | 
**next_cursor** | **str** | Cursor da próxima página. Ausente na última página. | [optional] 

## Example

```python
from payzu_hub.models.withdraw_list import WithdrawList

# TODO update the JSON string below
json = "{}"
# create an instance of WithdrawList from a JSON string
withdraw_list_instance = WithdrawList.from_json(json)
# print the JSON string representation of the object
print(WithdrawList.to_json())

# convert the object into a dict
withdraw_list_dict = withdraw_list_instance.to_dict()
# create an instance of WithdrawList from a dict
withdraw_list_from_dict = WithdrawList.from_dict(withdraw_list_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


