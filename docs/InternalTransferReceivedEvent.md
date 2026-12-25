# InternalTransferReceivedEvent


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**transfer_id** | **str** | Identificador da transferência: o mesmo &#x60;id&#x60; que a API retorna, e o mesmo nas duas pontas. | 
**status** | **str** |  | 
**amount** | **int** | O que entrou, em centavos. | 
**origin_account** | [**InternalTransferSentEventDestinationAccount**](InternalTransferSentEventDestinationAccount.md) | Agência e número da conta que enviou. | 
**confirmed_at** | **str** | Quando o dinheiro entrou (ISO 8601), o mesmo &#x60;confirmedAt&#x60; da consulta e do lado de quem pagou. Sempre vem em aviso novo; pode faltar no reenvio de um aviso anterior ao campo. | [optional] 

## Example

```python
from payzu_hub.models.internal_transfer_received_event import InternalTransferReceivedEvent

# TODO update the JSON string below
json = "{}"
# create an instance of InternalTransferReceivedEvent from a JSON string
internal_transfer_received_event_instance = InternalTransferReceivedEvent.from_json(json)
# print the JSON string representation of the object
print(InternalTransferReceivedEvent.to_json())

# convert the object into a dict
internal_transfer_received_event_dict = internal_transfer_received_event_instance.to_dict()
# create an instance of InternalTransferReceivedEvent from a dict
internal_transfer_received_event_from_dict = InternalTransferReceivedEvent.from_dict(internal_transfer_received_event_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


