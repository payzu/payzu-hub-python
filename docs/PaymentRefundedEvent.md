# PaymentRefundedEvent


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**payment_id** | **str** | Identificador da cobrança: o mesmo &#x60;id&#x60; que a API retorna. Aceito em &#x60;GET /transactions/payment/{paymentId}&#x60;. | 
**status** | **str** |  | 
**amount** | **int** | Valor cobrado, em centavos. | 
**service_fee** | **int** | Tarifa do recebimento, em centavos. | 
**net_amount** | **int** | &#x60;amount − serviceFee&#x60;: o que foi creditado no recebimento. | 
**debited_amount** | **int** | O que saiu da conta, o valor cheio, em centavos. | 
**end_to_end_id** | **str** | End-to-end do Pix, quando o banco parceiro informa. | [optional] 
**metadata** | **Dict[str, object]** | O &#x60;metadata&#x60; enviado na criação. Só quando enviado e não vazio. | [optional] 
**external_ref** | **str** | A &#x60;externalRef&#x60; enviada na criação. Só quando enviada. | [optional] 
**paid_at** | **str** | Só no &#x60;PAYMENT_PAID&#x60;: quando a cobrança foi paga (ISO 8601), o mesmo &#x60;paidAt&#x60; da consulta. | [optional] 
**refunded_at** | **str** | Só no &#x60;PAYMENT_REFUNDED&#x60;: quando o valor inteiro voltou ao pagador (ISO 8601), o mesmo &#x60;refundedAt&#x60; da consulta. | [optional] 
**payer** | [**PaymentPaidEventPayer**](PaymentPaidEventPayer.md) | Só no &#x60;PAYMENT_PAID&#x60;: quem de fato pagou, como o banco informou, com o documento mascarado. O mesmo &#x60;payer&#x60; da consulta. Some quando o banco não informou nada. | [optional] 

## Example

```python
from payzu_hub.models.payment_refunded_event import PaymentRefundedEvent

# TODO update the JSON string below
json = "{}"
# create an instance of PaymentRefundedEvent from a JSON string
payment_refunded_event_instance = PaymentRefundedEvent.from_json(json)
# print the JSON string representation of the object
print(PaymentRefundedEvent.to_json())

# convert the object into a dict
payment_refunded_event_dict = payment_refunded_event_instance.to_dict()
# create an instance of PaymentRefundedEvent from a dict
payment_refunded_event_from_dict = PaymentRefundedEvent.from_dict(payment_refunded_event_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


