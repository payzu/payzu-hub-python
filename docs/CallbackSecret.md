# CallbackSecret


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**secret** | **str** | Segredo de callback da conta. Assina os avisos enviados à &#x60;callbackUrl&#x60; e só aparece nesta resposta. | 

## Example

```python
from payzu_hub.models.callback_secret import CallbackSecret

# TODO update the JSON string below
json = "{}"
# create an instance of CallbackSecret from a JSON string
callback_secret_instance = CallbackSecret.from_json(json)
# print the JSON string representation of the object
print(CallbackSecret.to_json())

# convert the object into a dict
callback_secret_dict = callback_secret_instance.to_dict()
# create an instance of CallbackSecret from a dict
callback_secret_from_dict = CallbackSecret.from_dict(callback_secret_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


