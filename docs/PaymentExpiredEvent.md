# PaymentExpiredEvent


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**payment_id** | **str** | Identificador da cobrança: o mesmo &#x60;id&#x60; que a API retorna. Aceito em &#x60;GET /transactions/payment/{paymentId}&#x60;. | 
**status** | **str** |  | 
**amount** | **int** | Valor cobrado, em centavos. | 
**metadata** | **Dict[str, object]** | O &#x60;metadata&#x60; enviado na criação. Só quando enviado e não vazio. | [optional] 
**external_ref** | **str** | A &#x60;externalRef&#x60; enviada na criação. Só quando enviada. | [optional] 
**expired_at** | **datetime** | Data e hora em que a cobrança expirou ou foi cancelada. | 
**canceled_at** | **datetime** | Data e hora do cancelamento da cobrança; nulo se venceu pelo prazo. | 

## Example

```python
from payzu_hub.models.payment_expired_event import PaymentExpiredEvent

# TODO update the JSON string below
json = "{}"
# create an instance of PaymentExpiredEvent from a JSON string
payment_expired_event_instance = PaymentExpiredEvent.from_json(json)
# print the JSON string representation of the object
print(PaymentExpiredEvent.to_json())

# convert the object into a dict
payment_expired_event_dict = payment_expired_event_instance.to_dict()
# create an instance of PaymentExpiredEvent from a dict
payment_expired_event_from_dict = PaymentExpiredEvent.from_dict(payment_expired_event_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


