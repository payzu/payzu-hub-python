# InternalTransferReceivedWebhook


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**event** | **str** | Evento. O mesmo de &#x60;X-Payzu-Event&#x60;. | 
**id** | **str** | Identificador da entrega, o mesmo de &#x60;X-Payzu-Delivery&#x60;. Igual em todas as tentativas e no reenvio. | 
**event_id** | **str** | Identificador do evento, o mesmo de &#x60;X-Payzu-Event-Id&#x60;. Igual em todos os destinos do mesmo evento, em todas as tentativas e no reenvio. Use para não processar o mesmo evento duas vezes. | 
**sent_at** | **datetime** | Quando a primeira tentativa foi montada. Não muda na retentativa nem no reenvio. | 
**account_id** | **str** | Conta que produziu o evento. | 
**data** | [**InternalTransferReceivedEvent**](InternalTransferReceivedEvent.md) | Corpo do evento. | 

## Example

```python
from payzu_hub.models.internal_transfer_received_webhook import InternalTransferReceivedWebhook

# TODO update the JSON string below
json = "{}"
# create an instance of InternalTransferReceivedWebhook from a JSON string
internal_transfer_received_webhook_instance = InternalTransferReceivedWebhook.from_json(json)
# print the JSON string representation of the object
print(InternalTransferReceivedWebhook.to_json())

# convert the object into a dict
internal_transfer_received_webhook_dict = internal_transfer_received_webhook_instance.to_dict()
# create an instance of InternalTransferReceivedWebhook from a dict
internal_transfer_received_webhook_from_dict = InternalTransferReceivedWebhook.from_dict(internal_transfer_received_webhook_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


