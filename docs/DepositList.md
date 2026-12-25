# DepositList


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**data** | [**List[Deposit]**](Deposit.md) | Depósitos da página, do mais recente para o mais antigo pela data do recebimento. | 
**next_cursor** | **str** | Cursor da próxima página. Ausente na última página. | [optional] 

## Example

```python
from payzu_hub.models.deposit_list import DepositList

# TODO update the JSON string below
json = "{}"
# create an instance of DepositList from a JSON string
deposit_list_instance = DepositList.from_json(json)
# print the JSON string representation of the object
print(DepositList.to_json())

# convert the object into a dict
deposit_list_dict = deposit_list_instance.to_dict()
# create an instance of DepositList from a dict
deposit_list_from_dict = DepositList.from_dict(deposit_list_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


