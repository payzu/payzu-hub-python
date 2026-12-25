# StatementEntry


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | Identificador da linha. Serve só como cursor da paginação. | 
**amount** | **int** | Valor com sinal: positivo entrou, negativo saiu. Em centavos. | 
**balance_after** | **int** | Saldo disponível depois da linha. Em centavos. | 
**description** | **str** | Rótulo curto, para exibir. É o texto de quando a linha foi registrada, e não muda depois; o estado atual está em &#x60;status&#x60;. | 
**end_to_end_id** | **str** | Identificador end-to-end do Pix de origem, inclusive em devolução e MED. &#x60;null&#x60; quando não se aplica. | 
**infraction_protocol** | **str** | Protocolo da contestação, nas linhas de MED. | 
**gross** | **int** | Valor cheio da operação. No recebimento, o que o pagador pagou; no saque, o que chegou ao destino. Em centavos. | 
**fee** | **int** | Tarifa da operação. Em centavos. | 
**status** | **str** | Estado atual da operação, em saque, devolução e transferência: &#x60;PROCESSING&#x60; em andamento, &#x60;SETTLED&#x60; concluída, &#x60;RETURNED&#x60; recusada com o valor de volta. &#x60;null&#x60; nas demais. | 
**status_reason** | **str** | Mensagem fixa, para exibir, quando o banco parceiro recusou aprovar o saque e o valor segue reservado. &#x60;null&#x60; nas outras linhas. | 
**status_at** | **datetime** | Quando a operação concluiu ou voltou. | 
**payout_operation** | **str** | Nas linhas de saque: &#x60;WITHDRAW&#x60; (saque para chave) ou &#x60;EXTERNAL_PAYMENT&#x60; (pagamento de QR Code). | 
**counterparty** | [**StatementEntryCounterparty**](StatementEntryCounterparty.md) | Com quem foi a operação. &#x60;null&#x60; onde não há outra parte, como nas linhas de infração MED. | 
**posted_at** | **datetime** | Quando o dinheiro se moveu. | 
**failure_code** | **str** | Categoria da falha do saque ou pagamento de QR Code; nulo quando não falhou. | 

## Example

```python
from payzu_hub.models.statement_entry import StatementEntry

# TODO update the JSON string below
json = "{}"
# create an instance of StatementEntry from a JSON string
statement_entry_instance = StatementEntry.from_json(json)
# print the JSON string representation of the object
print(StatementEntry.to_json())

# convert the object into a dict
statement_entry_dict = statement_entry_instance.to_dict()
# create an instance of StatementEntry from a dict
statement_entry_from_dict = StatementEntry.from_dict(statement_entry_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


