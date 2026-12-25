# InfractionOpenedEvent


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**protocol** | **str** | Protocolo da infração. Aceito em &#x60;GET /transactions/infractions/{protocol}&#x60;. | 
**status** | **str** |  | 
**payment_id** | **str** | Quando a infração é sobre uma cobrança. | [optional] 
**deposit_id** | **str** | Quando a infração é sobre um depósito. Vem um dos dois. | [optional] 
**amount** | **int** | Valor da cobrança ou do depósito contestado, em centavos. | 
**report_details** | **str** | Relato de quem contestou. | 
**due_at** | **datetime** | Prazo de resposta, quando há. | [optional] 
**blocked_amount** | **int** | O que foi separado do saldo, em centavos. Só quando maior que zero. | [optional] 
**metadata** | **Dict[str, object]** | O &#x60;metadata&#x60; enviado na criação da cobrança. Só quando a infração é sobre uma cobrança, e ele foi enviado e não está vazio. | [optional] 
**closed_at** | **str** | Só no &#x60;INFRACTION_CLOSED&#x60; com &#x60;status&#x60; &#x60;CLOSED&#x60;: quando a contestação foi encerrada (ISO 8601), o mesmo &#x60;closedAt&#x60; da consulta. Some no &#x60;CANCELLED&#x60;. | [optional] 
**external_ref** | **str** | A &#x60;externalRef&#x60; enviada na criação da cobrança. Só quando a infração é sobre uma cobrança e ela foi enviada. | [optional] 

## Example

```python
from payzu_hub.models.infraction_opened_event import InfractionOpenedEvent

# TODO update the JSON string below
json = "{}"
# create an instance of InfractionOpenedEvent from a JSON string
infraction_opened_event_instance = InfractionOpenedEvent.from_json(json)
# print the JSON string representation of the object
print(InfractionOpenedEvent.to_json())

# convert the object into a dict
infraction_opened_event_dict = infraction_opened_event_instance.to_dict()
# create an instance of InfractionOpenedEvent from a dict
infraction_opened_event_from_dict = InfractionOpenedEvent.from_dict(infraction_opened_event_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


