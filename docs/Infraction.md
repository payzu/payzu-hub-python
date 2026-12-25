# Infraction


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**protocol** | **str** | Protocolo da contestação. É o identificador usado na consulta e nos webhooks. | 
**type** | **str** | Motivo alegado. | 
**status** | **str** | Etapa da contestação. &#x60;OPEN&#x60;, &#x60;CLOSED&#x60; e &#x60;CANCELLED&#x60; movem dinheiro; as demais são etapas entre os bancos. A cancelada devolve o valor bloqueado inteiro, sem taxa de análise. | 
**reported_by** | **str** | Ponta que abriu a contestação. | 
**report_details** | **str** | Relato de quem abriu. | 
**analysis_result** | **str** | Desfecho, quando &#x60;CLOSED&#x60;. &#x60;AGREED&#x60;: procedente, o valor volta ao pagador. &#x60;DISAGREED&#x60;: improcedente, o valor fica com você. | 
**analysis_details** | **str** | Justificativa do desfecho. | 
**end_to_end_id** | **str** | End-to-end do Pix contestado. | 
**blocked_amount** | **int** | Valor separado do disponível enquanto a análise corre. Em centavos. | 
**fee_charged** | **int** | Taxa de análise cobrada. &#x60;0&#x60; até o desfecho. Em centavos. | 
**settled_amount** | **int** | Quanto voltou ao pagador. &#x60;0&#x60; até o desfecho. Em centavos. | 
**reported_at** | **datetime** | Quando foi aberta. | 
**due_at** | **datetime** | Prazo para responder. &#x60;null&#x60; quando não há. | 
**closed_at** | **datetime** | Quando foi encerrada. | 
**origin** | [**InfractionOrigin**](InfractionOrigin.md) | Operação contestada. | 

## Example

```python
from payzu_hub.models.infraction import Infraction

# TODO update the JSON string below
json = "{}"
# create an instance of Infraction from a JSON string
infraction_instance = Infraction.from_json(json)
# print the JSON string representation of the object
print(Infraction.to_json())

# convert the object into a dict
infraction_dict = infraction_instance.to_dict()
# create an instance of Infraction from a dict
infraction_from_dict = Infraction.from_dict(infraction_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


