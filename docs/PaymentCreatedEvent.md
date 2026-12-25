# PaymentCreatedEvent


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**payment_id** | **str** | Identificador da cobrança: o mesmo &#x60;id&#x60; que a API retorna. Aceito em &#x60;GET /transactions/payment/{paymentId}&#x60;. | 
**status** | **str** |  | 
**amount** | **int** | Valor cobrado, em centavos. | 
**method** | **str** | Meio de pagamento. | 
**created_at** | **datetime** | Data de criação, ISO 8601. | 
**qr_code** | **str** | Pix copia e cola, quando o banco parceiro informa. | [optional] 
**metadata** | **Dict[str, object]** | O &#x60;metadata&#x60; enviado na criação. Só quando enviado e não vazio. | [optional] 
**external_ref** | **str** | A &#x60;externalRef&#x60; enviada na criação. Só quando enviada. | [optional] 
**expires_at** | **datetime** | Até quando o QR Code pode ser pago. | 

## Example

```python
from payzu_hub.models.payment_created_event import PaymentCreatedEvent

# TODO update the JSON string below
json = "{}"
# create an instance of PaymentCreatedEvent from a JSON string
payment_created_event_instance = PaymentCreatedEvent.from_json(json)
# print the JSON string representation of the object
print(PaymentCreatedEvent.to_json())

# convert the object into a dict
payment_created_event_dict = payment_created_event_instance.to_dict()
# create an instance of PaymentCreatedEvent from a dict
payment_created_event_from_dict = PaymentCreatedEvent.from_dict(payment_created_event_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


