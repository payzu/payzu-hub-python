# WithdrawRefundReceivedEvent


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**deposit_id** | **str** | Identificador do crédito da devolução. | 
**withdraw_id** | **str** | Saque cujo Pix voltou, o mesmo &#x60;withdrawId&#x60; dos eventos de saque. | 
**amount** | **int** | Valor devolvido, creditado sem tarifa, em centavos. | 
**original_amount** | **int** | O que o saque mandou ao destino, sem a tarifa, em centavos. | 
**partial** | **bool** | &#x60;true&#x60; quando voltou menos do que saiu. | 
**end_to_end_id** | **str** | End-to-end da devolução. | 
**original_end_to_end_id** | **str** | End-to-end do Pix que saiu. | 
**returned_at** | **datetime** | Quando a devolução caiu na conta. | 

## Example

```python
from payzu_hub.models.withdraw_refund_received_event import WithdrawRefundReceivedEvent

# TODO update the JSON string below
json = "{}"
# create an instance of WithdrawRefundReceivedEvent from a JSON string
withdraw_refund_received_event_instance = WithdrawRefundReceivedEvent.from_json(json)
# print the JSON string representation of the object
print(WithdrawRefundReceivedEvent.to_json())

# convert the object into a dict
withdraw_refund_received_event_dict = withdraw_refund_received_event_instance.to_dict()
# create an instance of WithdrawRefundReceivedEvent from a dict
withdraw_refund_received_event_from_dict = WithdrawRefundReceivedEvent.from_dict(withdraw_refund_received_event_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


