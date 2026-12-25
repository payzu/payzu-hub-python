# InfractionClosedEvent


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**protocol** | **str** | Protocolo da infração. Aceito em &#x60;GET /transactions/infractions/{protocol}&#x60;. | 
**status** | **str** | &#x60;CLOSED&#x60; quando foi encerrada; &#x60;CANCELLED&#x60; quando foi cancelada. | 
**payment_id** | **str** | Quando a infração é sobre uma cobrança. | [optional] 
**deposit_id** | **str** | Quando a infração é sobre um depósito. Vem um dos dois. | [optional] 
**amount** | **int** | Valor da cobrança ou do depósito contestado, em centavos. | 
**report_details** | **str** | Relato de quem contestou. | 
**analysis_result** | **str** | &#x60;AGREED&#x60; (procedente) ou &#x60;DISAGREED&#x60; (improcedente), quando há. | [optional] 
**due_at** | **datetime** | Prazo de resposta, quando há. | [optional] 
**blocked_amount** | **int** | O que foi separado do saldo, em centavos. Só quando maior que zero. | [optional] 
**settled_amount** | **int** | O que voltou ao pagador, em centavos. Pode ser &#x60;0&#x60;. | 
**fee_charged** | **int** | Taxa de análise cobrada, em centavos. Pode ser &#x60;0&#x60;. | 
**metadata** | **Dict[str, object]** | O &#x60;metadata&#x60; enviado na criação da cobrança. Só quando a infração é sobre uma cobrança, e ele foi enviado e não está vazio. | [optional] 
**closed_at** | **str** | Só no &#x60;INFRACTION_CLOSED&#x60; com &#x60;status&#x60; &#x60;CLOSED&#x60;: quando a contestação foi encerrada (ISO 8601), o mesmo &#x60;closedAt&#x60; da consulta. Some no &#x60;CANCELLED&#x60;. | [optional] 
**external_ref** | **str** | A &#x60;externalRef&#x60; enviada na criação da cobrança. Só quando a infração é sobre uma cobrança e ela foi enviada. | [optional] 

## Example

```python
from payzu_hub.models.infraction_closed_event import InfractionClosedEvent

# TODO update the JSON string below
json = "{}"
# create an instance of InfractionClosedEvent from a JSON string
infraction_closed_event_instance = InfractionClosedEvent.from_json(json)
# print the JSON string representation of the object
print(InfractionClosedEvent.to_json())

# convert the object into a dict
infraction_closed_event_dict = infraction_closed_event_instance.to_dict()
# create an instance of InfractionClosedEvent from a dict
infraction_closed_event_from_dict = InfractionClosedEvent.from_dict(infraction_closed_event_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


