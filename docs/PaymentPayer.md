# PaymentPayer


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** | Nome de quem pagou. | 
**document** | **str** | CPF mascarado (&#x60;***.982.247-**&#x60;) ou CNPJ formatado. | 
**bank** | [**WithdrawBank**](WithdrawBank.md) | Instituição de quem pagou. &#x60;null&#x60; quando o banco não informou. | 

## Example

```python
from payzu_hub.models.payment_payer import PaymentPayer

# TODO update the JSON string below
json = "{}"
# create an instance of PaymentPayer from a JSON string
payment_payer_instance = PaymentPayer.from_json(json)
# print the JSON string representation of the object
print(PaymentPayer.to_json())

# convert the object into a dict
payment_payer_dict = payment_payer_instance.to_dict()
# create an instance of PaymentPayer from a dict
payment_payer_from_dict = PaymentPayer.from_dict(payment_payer_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


