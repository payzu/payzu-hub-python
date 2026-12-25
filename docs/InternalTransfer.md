# InternalTransfer


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | Identificador da transferência, no formato &#x60;P&#x60; + data e hora de Brasília (&#x60;AAAAMMDDhhmmss&#x60;) + 10 caracteres + &#x60;C&#x60; + número da conta. | 
**status** | **str** | &#x60;AWAITING_APPROVAL&#x60;: pedida pelo painel, em conta com regra de aprovação, e ainda sem decisão; o valor fica reservado. &#x60;REQUESTED&#x60;: sem desfecho, depois de um &#x60;502&#x60; sem resposta ou com recusa temporária do banco parceiro. &#x60;CONFIRMED&#x60;: o valor está na outra conta. &#x60;FAILED&#x60;: não saiu. &#x60;CANCELLED&#x60;: a aprovação foi recusada, venceu ou o pedido foi cancelado antes do envio, e o valor voltou ao saldo. A transferência pedida pela API não passa por aprovação. Do lado de quem recebe, só &#x60;CONFIRMED&#x60;. | 
**side** | **str** | Ponta em que a sua conta está: &#x60;SENT&#x60; (enviou) ou &#x60;RECEIVED&#x60; (recebeu). | 
**amount** | **int** | Valor que chegou ao destino. Em centavos. | 
**service_fee** | **int** | Tarifa. &#x60;0&#x60; do lado de quem recebe. Em centavos. | 
**total_debited** | **int** | &#x60;amount + serviceFee&#x60;. &#x60;0&#x60; do lado de quem recebe. Em centavos. | 
**counterparty** | [**InternalTransferCounterparty**](InternalTransferCounterparty.md) | A outra conta: quem recebeu, se você enviou; quem enviou, se você recebeu. | 
**comment** | **str** | Texto do comprovante. | 
**failure_reason** | **str** | Mensagem fixa, para exibir, quando a transferência foi recusada ou cancelada. Não traz o motivo detalhado. &#x60;null&#x60; quando não houve recusa nem cancelamento. | 
**callback_url** | **str** | A &#x60;callbackUrl&#x60; enviada na criação, como foi aceita. &#x60;null&#x60; quando não houve. &#x60;null&#x60; do lado de quem recebeu. | 
**created_at** | **datetime** | Data e hora em ISO 8601, UTC. | 
**confirmed_at** | **datetime** | Quando foi concluída. &#x60;null&#x60; até concluir. | 
**failed_at** | **datetime** | Quando falhou. &#x60;null&#x60; se não falhou, também na &#x60;CANCELLED&#x60;. | 
**external_ref** | **str** | A &#x60;externalRef&#x60; enviada na criação. &#x60;null&#x60; quando não houve. &#x60;null&#x60; do lado de quem recebeu. | 
**metadata** | **Dict[str, object]** | O &#x60;metadata&#x60; enviado na criação, como veio. &#x60;null&#x60; quando não houve ou veio vazio. &#x60;null&#x60; do lado de quem recebeu. | 
**idempotency_key** | **str** | A &#x60;Idempotency-Key&#x60; do pedido. &#x60;null&#x60; quando o pedido não a trouxe. &#x60;null&#x60; do lado de quem recebeu. | 

## Example

```python
from payzu_hub.models.internal_transfer import InternalTransfer

# TODO update the JSON string below
json = "{}"
# create an instance of InternalTransfer from a JSON string
internal_transfer_instance = InternalTransfer.from_json(json)
# print the JSON string representation of the object
print(InternalTransfer.to_json())

# convert the object into a dict
internal_transfer_dict = internal_transfer_instance.to_dict()
# create an instance of InternalTransfer from a dict
internal_transfer_from_dict = InternalTransfer.from_dict(internal_transfer_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


