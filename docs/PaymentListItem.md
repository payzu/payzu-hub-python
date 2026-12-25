# PaymentListItem


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | Identificador da cobrança. | 
**method** | **str** | Meio de pagamento. | 
**status** | **str** | Estado da cobrança. | 
**amount** | **int** | Valor cobrado. Em centavos. | 
**net_amount** | **int** | O que é creditado na conta, já sem a tarifa. Em centavos. | 
**refunded_amount** | **int** | Quanto já voltou ao pagador, só estornos concluídos. Em centavos. | 
**refund_in_progress_amount** | **int** | Estorno em andamento. Em centavos. | 
**description** | **str** | Texto exibido para quem paga. | 
**payer_name** | **str** | Nome do pagador informado na criação. | 
**payer_document** | **str** | Documento do pagador informado na criação, só dígitos. | 
**created_at** | **datetime** | Data e hora em ISO 8601, UTC. | 
**paid_at** | **datetime** | Quando foi paga. &#x60;null&#x60; até pagar. | 
**service_fee** | **int** | Tarifa do recebimento, em centavos. | 
**refunded_at** | **datetime** | Data e hora da devolução total. | 
**external_ref** | **str** | Sua referência, como enviada na criação. | 
**end_to_end_id** | **str** | ID end-to-end do Pix que pagou. | 
**expires_at** | **datetime** | Até quando o QR Code pode ser pago. | 
**expired_at** | **datetime** | Data e hora em que deixou de ser pagável. | 
**canceled_at** | **datetime** | Data e hora do cancelamento. | 

## Example

```python
from payzu_hub.models.payment_list_item import PaymentListItem

# TODO update the JSON string below
json = "{}"
# create an instance of PaymentListItem from a JSON string
payment_list_item_instance = PaymentListItem.from_json(json)
# print the JSON string representation of the object
print(PaymentListItem.to_json())

# convert the object into a dict
payment_list_item_dict = payment_list_item_instance.to_dict()
# create an instance of PaymentListItem from a dict
payment_list_item_from_dict = PaymentListItem.from_dict(payment_list_item_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


