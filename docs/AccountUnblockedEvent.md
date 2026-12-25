# AccountUnblockedEvent


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**status** | **str** |  | 
**blocked_operations** | **List[str]** | Sempre vazia: nenhuma operação fica recusada. | 
**changed_at** | **datetime** | Quando a situação da conta mudou. | 

## Example

```python
from payzu_hub.models.account_unblocked_event import AccountUnblockedEvent

# TODO update the JSON string below
json = "{}"
# create an instance of AccountUnblockedEvent from a JSON string
account_unblocked_event_instance = AccountUnblockedEvent.from_json(json)
# print the JSON string representation of the object
print(AccountUnblockedEvent.to_json())

# convert the object into a dict
account_unblocked_event_dict = account_unblocked_event_instance.to_dict()
# create an instance of AccountUnblockedEvent from a dict
account_unblocked_event_from_dict = AccountUnblockedEvent.from_dict(account_unblocked_event_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


