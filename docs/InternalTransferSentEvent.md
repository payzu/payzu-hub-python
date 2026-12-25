# InternalTransferSentEvent


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**transfer_id** | **str** | Identificador da transferência: o mesmo &#x60;id&#x60; que a API retorna, e o mesmo nas duas pontas. | 
**status** | **str** |  | 
**amount** | **int** | O que foi para o destino, em centavos. | 
**service_fee** | **int** | Tarifa, em centavos. | 
**total_debited** | **int** | &#x60;amount + serviceFee&#x60;: o que saiu da conta. | 
**destination_account** | [**InternalTransferSentEventDestinationAccount**](InternalTransferSentEventDestinationAccount.md) | Agência e número da conta que recebeu. | 
**external_ref** | **str** | A &#x60;externalRef&#x60; enviada na criação. Só quando enviada. | [optional] 
**metadata** | **Dict[str, object]** | O &#x60;metadata&#x60; enviado na criação. Só quando enviado e não vazio. | [optional] 
**idempotency_key** | **str** | A &#x60;Idempotency-Key&#x60; do pedido. Só quando o pedido a trouxe. | [optional] 
**confirmed_at** | **str** | Quando o dinheiro chegou ao destino (ISO 8601), o mesmo &#x60;confirmedAt&#x60; da consulta. Sempre vem em aviso novo; pode faltar no reenvio de um aviso anterior ao campo. | [optional] 

## Example

```python
from payzu_hub.models.internal_transfer_sent_event import InternalTransferSentEvent

# TODO update the JSON string below
json = "{}"
# create an instance of InternalTransferSentEvent from a JSON string
internal_transfer_sent_event_instance = InternalTransferSentEvent.from_json(json)
# print the JSON string representation of the object
print(InternalTransferSentEvent.to_json())

# convert the object into a dict
internal_transfer_sent_event_dict = internal_transfer_sent_event_instance.to_dict()
# create an instance of InternalTransferSentEvent from a dict
internal_transfer_sent_event_from_dict = InternalTransferSentEvent.from_dict(internal_transfer_sent_event_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


