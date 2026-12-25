# RefundAttempt


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | Identificador do estorno. É o &#x60;refundId&#x60; dos webhooks &#x60;REFUND_COMPLETED&#x60; e &#x60;REFUND_FAILED&#x60;. | 
**status** | **str** | &#x60;PROCESSING&#x60;: valor reservado e devolução a caminho. &#x60;SETTLED&#x60;: devolvido ao pagador. &#x60;RELEASED&#x60;: recusado, com o valor de volta ao saldo. | 
**amount** | **int** | Valor devolvido ao pagador. Em centavos. | 
**service_fee** | **int** | Tarifa do estorno. Em centavos. | 
**total_debited** | **int** | &#x60;amount + serviceFee&#x60;: o que sai da conta. Em centavos. | 
**end_to_end_id** | **str** | End-to-end do Pix de devolução. &#x60;null&#x60; até concluir. | 
**rejected_reason** | **str** | Mensagem fixa, para exibir, preenchida quando o banco recusou o estorno. | 
**requested_at** | **datetime** | Quando o estorno foi pedido. ISO 8601, UTC. | 
**settled_at** | **datetime** | Quando o estorno foi concluído. &#x60;null&#x60; até concluir. | 
**released_at** | **datetime** | Quando o valor voltou ao saldo, após recusa. &#x60;null&#x60; se não houve recusa. | 

## Example

```python
from payzu_hub.models.refund_attempt import RefundAttempt

# TODO update the JSON string below
json = "{}"
# create an instance of RefundAttempt from a JSON string
refund_attempt_instance = RefundAttempt.from_json(json)
# print the JSON string representation of the object
print(RefundAttempt.to_json())

# convert the object into a dict
refund_attempt_dict = refund_attempt_instance.to_dict()
# create an instance of RefundAttempt from a dict
refund_attempt_from_dict = RefundAttempt.from_dict(refund_attempt_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


