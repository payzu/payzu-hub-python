# WithdrawListItem


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | Identificador do saque, no formato &#x60;P&#x60; + data e hora de Brasília (&#x60;AAAAMMDDhhmmss&#x60;) + 10 caracteres + &#x60;C&#x60; + número da conta. | 
**status** | **str** | &#x60;PROCESSING&#x60;: a caminho, com o valor reservado. &#x60;CONFIRMED&#x60;: dinheiro entregue. &#x60;FAILED&#x60;: não saiu, e a reserva voltou ao saldo. | 
**operation** | **str** | &#x60;WITHDRAW&#x60;: saque para uma chave. &#x60;EXTERNAL_PAYMENT&#x60;: pagamento de QR Code. | 
**amount** | **int** | Valor que chega ao destino. Em centavos. | 
**service_fee** | **int** | Tarifa, somada por cima. Em centavos. | 
**total_debited** | **int** | &#x60;amount + serviceFee&#x60;: o que sai da conta. Em centavos. | 
**destination** | [**WithdrawDetailDestination**](WithdrawDetailDestination.md) | Destino do saque. | 
**comment** | **str** | Texto enviado ao destinatário. | 
**end_to_end_id** | **str** | End-to-end do Pix. &#x60;null&#x60; até o banco registrar. | 
**created_at** | **datetime** | Data e hora em ISO 8601, UTC. | 
**confirmed_at** | **datetime** | Quando o dinheiro chegou ao destino. | 
**external_ref** | **str** | A &#x60;externalRef&#x60; enviada na criação. &#x60;null&#x60; quando não houve. | 
**metadata** | **Dict[str, object]** | O &#x60;metadata&#x60; enviado na criação, como veio. &#x60;null&#x60; quando não houve ou veio vazio. | 
**idempotency_key** | **str** | A &#x60;Idempotency-Key&#x60; do pedido. &#x60;null&#x60; quando o pedido não a trouxe. | 
**failed_at** | **datetime** | Data e hora em que o saque falhou. | 
**failure_code** | **str** | Categoria da falha do saque ou pagamento de QR Code; nulo quando não falhou. | 

## Example

```python
from payzu_hub.models.withdraw_list_item import WithdrawListItem

# TODO update the JSON string below
json = "{}"
# create an instance of WithdrawListItem from a JSON string
withdraw_list_item_instance = WithdrawListItem.from_json(json)
# print the JSON string representation of the object
print(WithdrawListItem.to_json())

# convert the object into a dict
withdraw_list_item_dict = withdraw_list_item_instance.to_dict()
# create an instance of WithdrawListItem from a dict
withdraw_list_item_from_dict = WithdrawListItem.from_dict(withdraw_list_item_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


