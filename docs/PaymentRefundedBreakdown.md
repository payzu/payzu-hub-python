# PaymentRefundedBreakdown


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**refunds** | **int** | Devoluções concluídas que você pediu, em centavos. | 
**infractions** | **int** | Infrações MED encerradas a favor do pagador, em centavos. | 
**provider** | **int** | Valor devolvido pelo banco parceiro por conta própria, em centavos. | 

## Example

```python
from payzu_hub.models.payment_refunded_breakdown import PaymentRefundedBreakdown

# TODO update the JSON string below
json = "{}"
# create an instance of PaymentRefundedBreakdown from a JSON string
payment_refunded_breakdown_instance = PaymentRefundedBreakdown.from_json(json)
# print the JSON string representation of the object
print(PaymentRefundedBreakdown.to_json())

# convert the object into a dict
payment_refunded_breakdown_dict = payment_refunded_breakdown_instance.to_dict()
# create an instance of PaymentRefundedBreakdown from a dict
payment_refunded_breakdown_from_dict = PaymentRefundedBreakdown.from_dict(payment_refunded_breakdown_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


