# CallbackSecretStatus


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**has_callback_secret** | **bool** | Se a conta já tem segredo de callback. | 

## Example

```python
from payzu_hub.models.callback_secret_status import CallbackSecretStatus

# TODO update the JSON string below
json = "{}"
# create an instance of CallbackSecretStatus from a JSON string
callback_secret_status_instance = CallbackSecretStatus.from_json(json)
# print the JSON string representation of the object
print(CallbackSecretStatus.to_json())

# convert the object into a dict
callback_secret_status_dict = callback_secret_status_instance.to_dict()
# create an instance of CallbackSecretStatus from a dict
callback_secret_status_from_dict = CallbackSecretStatus.from_dict(callback_secret_status_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


