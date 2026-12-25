# DepositReceivedEvent


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**deposit_id** | **str** | Identificador do depósito. Aceito em &#x60;GET /transactions/deposit/{depositId}&#x60;. | 
**amount** | **int** | Valor recebido, em centavos. | 
**service_fee** | **int** | Tarifa do recebimento, em centavos. | 
**net_amount** | **int** | &#x60;amount − serviceFee&#x60;: o que foi creditado. | 
**blocked_amount** | **int** | Quanto do &#x60;netAmount&#x60; entrou retido, em centavos. &#x60;0&#x60; quando o depósito entrou livre; igual ao &#x60;netAmount&#x60; quando o recebimento de depósitos está desabilitado na conta. Enquanto retido, o valor não paga saque, pagamento nem devolução. | 
**method** | **str** | Como o dinheiro entrou: &#x60;PIX&#x60; ou &#x60;TED&#x60; recebida. | 
**end_to_end_id** | **str** | End-to-end do Pix recebido. &#x60;null&#x60; quando &#x60;method&#x60; é &#x60;TED&#x60;, que não tem end-to-end. | 
**payer_name** | **str** | Nome do pagador, quando o banco parceiro informa. | [optional] 
**payer_document** | **str** | CPF ou CNPJ do pagador, inteiro, como o banco parceiro informou. Só quando informado. | [optional] 
**paid_at** | **str** | Quando o PIX caiu (ISO 8601): a hora que o banco parceiro informou ou, sem ela, a hora em que recebemos o aviso dele. O mesmo &#x60;paidAt&#x60; da consulta. Sempre vem em aviso novo; pode faltar no reenvio de um aviso anterior ao campo. | [optional] 
**receiver_pix_key** | **str** | A chave da sua conta que recebeu o PIX, a mesma da consulta. Só quando o banco parceiro informa. | [optional] 

## Example

```python
from payzu_hub.models.deposit_received_event import DepositReceivedEvent

# TODO update the JSON string below
json = "{}"
# create an instance of DepositReceivedEvent from a JSON string
deposit_received_event_instance = DepositReceivedEvent.from_json(json)
# print the JSON string representation of the object
print(DepositReceivedEvent.to_json())

# convert the object into a dict
deposit_received_event_dict = deposit_received_event_instance.to_dict()
# create an instance of DepositReceivedEvent from a dict
deposit_received_event_from_dict = DepositReceivedEvent.from_dict(deposit_received_event_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


