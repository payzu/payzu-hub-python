# Deposit


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | Identificador do depósito. | 
**blocked_amount** | **int** | Valor líquido retido por controle de depósito, em centavos. &#x60;0&#x60; sem retenção. Não inclui o bloqueio de MED. | 
**blocked_at** | **datetime** | Quando a retenção foi registrada. &#x60;null&#x60; se não houve retenção. | 
**released_at** | **datetime** | Quando a PayZu liberou a retenção. &#x60;null&#x60; se não houve liberação. | 
**method** | **str** | Como o dinheiro entrou: &#x60;PIX&#x60; ou &#x60;TED&#x60; recebida. | 
**amount** | **int** | Valor que o pagador mandou. Em centavos. | 
**service_fee** | **int** | Tarifa do recebimento. Em centavos. | 
**net_amount** | **int** | &#x60;amount − serviceFee&#x60;: o que foi creditado. Em centavos. | 
**end_to_end_id** | **str** | End-to-end do Pix recebido. &#x60;null&#x60; quando &#x60;method&#x60; é &#x60;TED&#x60;, que não tem end-to-end. | 
**receiver_pix_key** | **str** | Chave da sua conta que recebeu. | 
**payer** | [**PaymentPayer**](PaymentPayer.md) | Quem pagou, como o banco informou. | 
**paid_at** | **datetime** | Quando o Pix caiu. | 
**created_at** | **datetime** | Data e hora em ISO 8601, UTC. | 
**refunded_amount** | **int** | Quanto já foi devolvido, só devoluções concluídas. Em centavos. | 
**refund_in_progress_amount** | **int** | Devolução em andamento. Em centavos. | 
**refundable_amount** | **int** | Quanto ainda pode ser devolvido, em centavos. &#x60;0&#x60; enquanto há retenção do depósito, devolução a caminho ou infração MED aberta. Sempre &#x60;0&#x60; quando &#x60;method&#x60; é &#x60;TED&#x60;, que não aceita devolução. | 
**open_infraction_protocol** | **str** | Protocolo da contestação MED aberta sobre o depósito. &#x60;null&#x60; quando não há. | 
**refunds** | [**List[RefundAttempt]**](RefundAttempt.md) | Devoluções do depósito, da mais recente para a mais antiga. | 
**withdraw_id** | **str** | Identificador do saque de origem quando o depósito é devolução de um saque seu. | 
**refunded_breakdown** | [**DepositRefundedBreakdown**](DepositRefundedBreakdown.md) | Decomposição de refundedAmount por causa. | 

## Example

```python
from payzu_hub.models.deposit import Deposit

# TODO update the JSON string below
json = "{}"
# create an instance of Deposit from a JSON string
deposit_instance = Deposit.from_json(json)
# print the JSON string representation of the object
print(Deposit.to_json())

# convert the object into a dict
deposit_dict = deposit_instance.to_dict()
# create an instance of Deposit from a dict
deposit_from_dict = Deposit.from_dict(deposit_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


