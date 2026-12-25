# PaymentRefunded


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | Identificador da cobrança, no formato &#x60;P&#x60; + data e hora de Brasília (&#x60;AAAAMMDDhhmmss&#x60;) + 10 caracteres + &#x60;C&#x60; + número da conta. | 
**method** | **str** | Meio de pagamento. | 
**status** | **str** | &#x60;PENDING&#x60;: aguardando pagamento. &#x60;PAID&#x60;: paga. &#x60;REFUNDED&#x60;: estornada por inteiro. &#x60;EXPIRED&#x60;: venceu sem pagamento. | 
**amount** | **int** | Valor cobrado. Em centavos. | 
**description** | **str** | Texto exibido para quem paga. | 
**service_fee** | **int** | Tarifa do recebimento, descontada do valor. Em centavos. | 
**net_amount** | **int** | &#x60;amount − serviceFee&#x60;: o que é creditado na conta. Em centavos. | 
**refunded_amount** | **int** | Quanto já voltou ao pagador, só estornos concluídos. Em centavos. | 
**refund_fee** | **int** | Tarifa cobrada nos estornos concluídos. Em centavos. | 
**refund_in_progress_amount** | **int** | Estorno pedido e ainda sem desfecho. Em centavos. | 
**refundable_amount** | **int** | Quanto ainda pode ser estornado. &#x60;0&#x60; enquanto não pagou, enquanto há estorno em andamento e enquanto há contestação MED aberta. Em centavos. | 
**open_infraction_protocol** | **str** | Protocolo da contestação MED aberta sobre a cobrança. &#x60;null&#x60; quando não há. | 
**external_ref** | **str** | Sua referência, como enviada. | 
**idempotency_key** | **str** | &#x60;Idempotency-Key&#x60; enviada na criação, como veio. &#x60;null&#x60; quando a criação não a enviou. | 
**callback_url** | **str** | A &#x60;callbackUrl&#x60; enviada na criação, como foi aceita. &#x60;null&#x60; quando não houve. | 
**created_at** | **datetime** | Data e hora em ISO 8601, UTC. | 
**paid_at** | **datetime** | Quando foi paga. &#x60;null&#x60; até pagar. | 
**refunded_at** | **datetime** | Quando foi estornada por inteiro. &#x60;null&#x60; até lá. | 
**pix** | [**PaymentPix**](PaymentPix.md) | Dados do QR Code. | 
**customer** | [**PaymentCustomer**](PaymentCustomer.md) | Pagador como informado na criação. | 
**payer** | [**PaymentPayer**](PaymentPayer.md) | Quem de fato pagou, como o banco informou. &#x60;null&#x60; até pagar. | 
**refunds** | [**List[RefundAttempt]**](RefundAttempt.md) | Estornos da cobrança, do mais recente para o mais antigo. | 
**refunded_breakdown** | [**PaymentRefundedBreakdown**](PaymentRefundedBreakdown.md) | Decomposição de refundedAmount por causa. | 
**expires_at** | **datetime** | Até quando o QR Code pode ser pago; nulo quando o banco não informa validade. | 
**expired_at** | **datetime** | Data e hora em que a cobrança deixou de ser pagável (vencimento ou cancelamento). | 
**canceled_at** | **datetime** | Data e hora do cancelamento da cobrança; nulo se não foi cancelada. | 
**refund** | [**RefundOutcome**](RefundOutcome.md) | Tentativa deste pedido: a que ele criou ou, na repetição com a mesma &#x60;Idempotency-Key&#x60;, a que a chave já tinha criado. É a mesma de &#x60;refunds&#x60;, com a chave junto. | 

## Example

```python
from payzu_hub.models.payment_refunded import PaymentRefunded

# TODO update the JSON string below
json = "{}"
# create an instance of PaymentRefunded from a JSON string
payment_refunded_instance = PaymentRefunded.from_json(json)
# print the JSON string representation of the object
print(PaymentRefunded.to_json())

# convert the object into a dict
payment_refunded_dict = payment_refunded_instance.to_dict()
# create an instance of PaymentRefunded from a dict
payment_refunded_from_dict = PaymentRefunded.from_dict(payment_refunded_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


