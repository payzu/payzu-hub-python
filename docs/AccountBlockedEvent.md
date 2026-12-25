# AccountBlockedEvent


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**status** | **str** |  | 
**blocked_operations** | **List[str]** | O que a API recusa enquanto o bloqueio vigora. &#x60;PIX_IN&#x60; vale para a cobrança, e &#x60;PIX_OUT&#x60; para o saque, o pagamento de copia e cola e a devolução. Um bloqueio que a PayZu não reconhece prende as quatro. | 
**changed_at** | **datetime** | Quando a situação da conta mudou. | 

## Example

```python
from payzu_hub.models.account_blocked_event import AccountBlockedEvent

# TODO update the JSON string below
json = "{}"
# create an instance of AccountBlockedEvent from a JSON string
account_blocked_event_instance = AccountBlockedEvent.from_json(json)
# print the JSON string representation of the object
print(AccountBlockedEvent.to_json())

# convert the object into a dict
account_blocked_event_dict = account_blocked_event_instance.to_dict()
# create an instance of AccountBlockedEvent from a dict
account_blocked_event_from_dict = AccountBlockedEvent.from_dict(account_blocked_event_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


