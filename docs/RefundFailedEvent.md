# RefundFailedEvent


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**refund_id** | **str** | Identificador da devolução: o &#x60;id&#x60; dentro de &#x60;refunds&#x60;, na cobrança ou no depósito. | 
**payment_id** | **str** | Quando a devolução é de uma cobrança. | [optional] 
**deposit_id** | **str** | Quando a devolução é de um depósito. Vem um dos dois. | [optional] 
**status** | **str** |  | 
**amount** | **int** | Valor pedido na devolução, em centavos. | 
**total_debited** | **int** | &#x60;amount&#x60; mais a tarifa de devolução, em centavos. | 
**reason** | **str** | Mensagem fixa, para exibir. Só quando há. | [optional] 
**metadata** | **Dict[str, object]** | O &#x60;metadata&#x60; enviado na criação da cobrança. Só quando a devolução é de uma cobrança, e ele foi enviado e não está vazio. | [optional] 
**settled_at** | **str** | Só no &#x60;REFUND_COMPLETED&#x60;: quando o estorno foi concluído (ISO 8601), o mesmo &#x60;settledAt&#x60; do item em &#x60;refunds[]&#x60;. | [optional] 
**released_at** | **str** | Só no &#x60;REFUND_FAILED&#x60;: quando o valor voltou ao saldo (ISO 8601), o mesmo &#x60;releasedAt&#x60; do item em &#x60;refunds[]&#x60;. | [optional] 
**external_ref** | **str** | A &#x60;externalRef&#x60; enviada na criação da cobrança. Só quando a devolução é de uma cobrança e ela foi enviada. | [optional] 

## Example

```python
from payzu_hub.models.refund_failed_event import RefundFailedEvent

# TODO update the JSON string below
json = "{}"
# create an instance of RefundFailedEvent from a JSON string
refund_failed_event_instance = RefundFailedEvent.from_json(json)
# print the JSON string representation of the object
print(RefundFailedEvent.to_json())

# convert the object into a dict
refund_failed_event_dict = refund_failed_event_instance.to_dict()
# create an instance of RefundFailedEvent from a dict
refund_failed_event_from_dict = RefundFailedEvent.from_dict(refund_failed_event_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


