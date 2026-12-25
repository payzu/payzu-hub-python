# InternalTransferCounterparty

A outra conta: quem recebeu, se você enviou; quem enviou, se você recebeu.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** | Nome da outra conta: o nome fantasia, ou a razão social quando não há. | 
**document** | **str** | Documento da outra conta: CPF mascarado ou CNPJ formatado. Vazio quando não é conhecido. | 
**bank** | [**WithdrawBank**](WithdrawBank.md) | Instituição da outra conta. &#x60;null&#x60; quando não informada. | 
**account** | [**InternalTransferSentEventDestinationAccount**](InternalTransferSentEventDestinationAccount.md) | Agência e número da outra conta: a de destino, se você enviou; a de origem, se você recebeu. | 

## Example

```python
from payzu_hub.models.internal_transfer_counterparty import InternalTransferCounterparty

# TODO update the JSON string below
json = "{}"
# create an instance of InternalTransferCounterparty from a JSON string
internal_transfer_counterparty_instance = InternalTransferCounterparty.from_json(json)
# print the JSON string representation of the object
print(InternalTransferCounterparty.to_json())

# convert the object into a dict
internal_transfer_counterparty_dict = internal_transfer_counterparty_instance.to_dict()
# create an instance of InternalTransferCounterparty from a dict
internal_transfer_counterparty_from_dict = InternalTransferCounterparty.from_dict(internal_transfer_counterparty_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


