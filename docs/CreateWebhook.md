# CreateWebhook


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**url** | **str** | URL HTTPS pública do endpoint. Até 2048 caracteres. | 
**events** | **List[str]** | Eventos que o endpoint recebe. Ao menos um. | 
**is_active** | **bool** | Se o endpoint recebe avisos. | [optional] 

## Example

```python
from payzu_hub.models.create_webhook import CreateWebhook

# TODO update the JSON string below
json = "{}"
# create an instance of CreateWebhook from a JSON string
create_webhook_instance = CreateWebhook.from_json(json)
# print the JSON string representation of the object
print(CreateWebhook.to_json())

# convert the object into a dict
create_webhook_dict = create_webhook_instance.to_dict()
# create an instance of CreateWebhook from a dict
create_webhook_from_dict = CreateWebhook.from_dict(create_webhook_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


