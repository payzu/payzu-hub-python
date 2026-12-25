# WebhookDelivery


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | Identificador da entrega. É o &#x60;X-Payzu-Delivery&#x60; e o &#x60;id&#x60; do corpo do aviso. | 
**event** | **str** | Evento avisado. | 
**status** | **str** | &#x60;PENDING&#x60;: ainda não foi tentada. &#x60;DELIVERED&#x60;: o seu endpoint respondeu &#x60;2xx&#x60;. &#x60;FAILED&#x60;: falhou e será tentada de novo. &#x60;ABANDONED&#x60;: a fila desistiu depois de 10 tentativas. | 
**attempts** | **int** | Tentativas feitas até agora, contando os reenvios. | 
**response_code** | **int** | Status HTTP que o seu endpoint devolveu na última tentativa. &#x60;null&#x60; quando ele não chegou a responder. | 
**webhook_id** | **str** | Webhook cadastrado que recebeu o aviso. &#x60;null&#x60; quando a entrega foi para a &#x60;callbackUrl&#x60; da operação. | 
**webhook_url** | **str** | Para onde o aviso foi: a URL do webhook ou a &#x60;callbackUrl&#x60; da operação. | 
**trigged_by** | **str** | Identificador interno da operação que gerou o aviso: cobrança, saque, transferência, depósito ou infração. | 
**created_at** | **datetime** | Quando a entrega foi criada. | 
**delivered_at** | **datetime** | Quando o seu endpoint recebeu pela primeira vez. O reenvio não muda. &#x60;null&#x60; enquanto não foi entregue. | 

## Example

```python
from payzu_hub.models.webhook_delivery import WebhookDelivery

# TODO update the JSON string below
json = "{}"
# create an instance of WebhookDelivery from a JSON string
webhook_delivery_instance = WebhookDelivery.from_json(json)
# print the JSON string representation of the object
print(WebhookDelivery.to_json())

# convert the object into a dict
webhook_delivery_dict = webhook_delivery_instance.to_dict()
# create an instance of WebhookDelivery from a dict
webhook_delivery_from_dict = WebhookDelivery.from_dict(webhook_delivery_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


