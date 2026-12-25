# WebhookSecretRotated


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | Identificador do endpoint. | 
**url** | **str** | URL do endpoint. | 
**events** | **List[str]** | Eventos assinados. | 
**is_active** | **bool** | Se o endpoint recebe avisos. | 
**created_at** | **datetime** | Data e hora em ISO 8601, UTC. | 
**updated_at** | **datetime** | Data e hora em ISO 8601, UTC. | 
**secret** | **str** | Segredo novo do endpoint. Assina os avisos e só aparece nesta resposta. | 
**previous_secret_expires_at** | **datetime** | Até quando o segredo anterior também assina os avisos, em &#x60;X-Payzu-Signature-Previous&#x60;: 24 horas depois da rotação. ISO 8601, UTC. | 

## Example

```python
from payzu_hub.models.webhook_secret_rotated import WebhookSecretRotated

# TODO update the JSON string below
json = "{}"
# create an instance of WebhookSecretRotated from a JSON string
webhook_secret_rotated_instance = WebhookSecretRotated.from_json(json)
# print the JSON string representation of the object
print(WebhookSecretRotated.to_json())

# convert the object into a dict
webhook_secret_rotated_dict = webhook_secret_rotated_instance.to_dict()
# create an instance of WebhookSecretRotated from a dict
webhook_secret_rotated_from_dict = WebhookSecretRotated.from_dict(webhook_secret_rotated_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


