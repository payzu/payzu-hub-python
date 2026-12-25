# WebhookCreated


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | Identificador do endpoint. | 
**url** | **str** | URL do endpoint. | 
**events** | **List[str]** | Eventos assinados. | 
**is_active** | **bool** | Se o endpoint recebe avisos. | 
**created_at** | **datetime** | Data e hora em ISO 8601, UTC. | 
**updated_at** | **datetime** | Data e hora em ISO 8601, UTC. | 
**secret** | **str** | Segredo do endpoint. Assina os avisos e só aparece nesta resposta. | 

## Example

```python
from payzu_hub.models.webhook_created import WebhookCreated

# TODO update the JSON string below
json = "{}"
# create an instance of WebhookCreated from a JSON string
webhook_created_instance = WebhookCreated.from_json(json)
# print the JSON string representation of the object
print(WebhookCreated.to_json())

# convert the object into a dict
webhook_created_dict = webhook_created_instance.to_dict()
# create an instance of WebhookCreated from a dict
webhook_created_from_dict = WebhookCreated.from_dict(webhook_created_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


