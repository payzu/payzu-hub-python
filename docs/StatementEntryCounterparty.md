# StatementEntryCounterparty


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** | Nome de quem pagou, nas entradas; de quem recebeu, nas saídas. Numa cobrança, o cliente que você informou. &#x60;null&#x60; quando não é conhecido. | 
**document** | **str** | Documento dessa pessoa: inteiro na cobrança; mascarado no Pix recebido sem cobrança e nas saídas. &#x60;null&#x60; quando não é conhecido. | 
**bank** | [**WithdrawBank**](WithdrawBank.md) | Instituição da outra parte. &#x60;null&#x60; quando não informada. | 
**pix_key** | **str** | Nas saídas por Pix, a chave de destino, mascarada. &#x60;null&#x60; nas entradas e na transferência entre contas. | 
**account** | [**InternalTransferSentEventDestinationAccount**](InternalTransferSentEventDestinationAccount.md) | Na transferência entre contas, a agência e o número da outra conta. &#x60;null&#x60; nas outras operações. | 

## Example

```python
from payzu_hub.models.statement_entry_counterparty import StatementEntryCounterparty

# TODO update the JSON string below
json = "{}"
# create an instance of StatementEntryCounterparty from a JSON string
statement_entry_counterparty_instance = StatementEntryCounterparty.from_json(json)
# print the JSON string representation of the object
print(StatementEntryCounterparty.to_json())

# convert the object into a dict
statement_entry_counterparty_dict = statement_entry_counterparty_instance.to_dict()
# create an instance of StatementEntryCounterparty from a dict
statement_entry_counterparty_from_dict = StatementEntryCounterparty.from_dict(statement_entry_counterparty_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


