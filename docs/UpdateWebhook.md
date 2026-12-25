# UpdateWebhook


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**url** | **str** | Nova URL HTTPS pública. | [optional] 
**events** | **List[str]** | Nova lista de eventos. Ao menos um. | [optional] 
**is_active** | **bool** | &#x60;false&#x60; para de enviar avisos ao endpoint na hora. | [optional] 

## Example

```python
from payzu_hub.models.update_webhook import UpdateWebhook

# TODO update the JSON string below
json = "{}"
# create an instance of UpdateWebhook from a JSON string
update_webhook_instance = UpdateWebhook.from_json(json)
# print the JSON string representation of the object
print(UpdateWebhook.to_json())

# convert the object into a dict
update_webhook_dict = update_webhook_instance.to_dict()
# create an instance of UpdateWebhook from a dict
update_webhook_from_dict = UpdateWebhook.from_dict(update_webhook_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


