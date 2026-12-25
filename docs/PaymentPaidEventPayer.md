# PaymentPaidEventPayer

Só no `PAYMENT_PAID`: quem de fato pagou, como o banco informou, com o documento mascarado. O mesmo `payer` da consulta. Some quando o banco não informou nada.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**bank** | [**WithdrawBank**](WithdrawBank.md) | Instituição da contraparte. &#x60;null&#x60; quando não informada. | 
**name** | **str** | Nome de quem pagou. &#x60;null&#x60; quando o banco não informou. | 
**document** | **str** | Documento de quem pagou: CPF mascarado (&#x60;***.982.247-**&#x60;) ou CNPJ formatado. &#x60;null&#x60; quando o banco não informou. | 

## Example

```python
from payzu_hub.models.payment_paid_event_payer import PaymentPaidEventPayer

# TODO update the JSON string below
json = "{}"
# create an instance of PaymentPaidEventPayer from a JSON string
payment_paid_event_payer_instance = PaymentPaidEventPayer.from_json(json)
# print the JSON string representation of the object
print(PaymentPaidEventPayer.to_json())

# convert the object into a dict
payment_paid_event_payer_dict = payment_paid_event_payer_instance.to_dict()
# create an instance of PaymentPaidEventPayer from a dict
payment_paid_event_payer_from_dict = PaymentPaidEventPayer.from_dict(payment_paid_event_payer_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


