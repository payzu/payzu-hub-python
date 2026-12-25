# InfractionDeadlineEvent


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**protocol** | **str** | Protocolo da infração. Aceito em &#x60;GET /transactions/infractions/{protocol}&#x60;. | 
**payment_id** | **str** | Quando a infração é sobre uma cobrança. | [optional] 
**deposit_id** | **str** | Quando a infração é sobre um depósito. Vem um dos dois. | [optional] 
**amount** | **int** | Valor contestado, em centavos. | 
**due_at** | **datetime** | Prazo de resposta. | 
**hours_remaining** | **int** | &#x60;48&#x60;, &#x60;24&#x60; ou &#x60;6&#x60;: o marco do aviso. | 
**metadata** | **Dict[str, object]** | O &#x60;metadata&#x60; enviado na criação da cobrança. Só quando a infração é sobre uma cobrança, e ele foi enviado e não está vazio. | [optional] 
**external_ref** | **str** | A &#x60;externalRef&#x60; enviada na criação da cobrança. Só quando a infração é sobre uma cobrança e ela foi enviada. | [optional] 

## Example

```python
from payzu_hub.models.infraction_deadline_event import InfractionDeadlineEvent

# TODO update the JSON string below
json = "{}"
# create an instance of InfractionDeadlineEvent from a JSON string
infraction_deadline_event_instance = InfractionDeadlineEvent.from_json(json)
# print the JSON string representation of the object
print(InfractionDeadlineEvent.to_json())

# convert the object into a dict
infraction_deadline_event_dict = infraction_deadline_event_instance.to_dict()
# create an instance of InfractionDeadlineEvent from a dict
infraction_deadline_event_from_dict = InfractionDeadlineEvent.from_dict(infraction_deadline_event_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


