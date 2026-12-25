# WebhookDeliveryDetail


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
**payload** | **object** | Corpo do aviso como foi enviado; é ele que o reenvio manda de novo. Passado o prazo de retenção depois do fim da entrega, vem mascarado, com a chave &#x60;_purgedAt&#x60;, e deixa de ser reenviável. | 
**response_body** | **str** | Trecho da resposta do seu endpoint na última tentativa, até 500 caracteres, ou o motivo da falha quando ele não respondeu. &#x60;null&#x60; antes da primeira tentativa. | 

## Example

```python
from payzu_hub.models.webhook_delivery_detail import WebhookDeliveryDetail

# TODO update the JSON string below
json = "{}"
# create an instance of WebhookDeliveryDetail from a JSON string
webhook_delivery_detail_instance = WebhookDeliveryDetail.from_json(json)
# print the JSON string representation of the object
print(WebhookDeliveryDetail.to_json())

# convert the object into a dict
webhook_delivery_detail_dict = webhook_delivery_detail_instance.to_dict()
# create an instance of WebhookDeliveryDetail from a dict
webhook_delivery_detail_from_dict = WebhookDeliveryDetail.from_dict(webhook_delivery_detail_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


