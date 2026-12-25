# ErrorResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**message** | **str** | Descrição em português, pronta para exibir. Pode mudar sem aviso. | 
**code** | **str** | Código estável do erro. É por ele que o seu sistema decide o que fazer. | 
**details** | **Dict[str, object]** | Contexto estruturado do erro, quando existe. | [optional] 
**request_id** | **str** | Identificador da requisição, o mesmo do cabeçalho X-Request-Id. | 

## Example

```python
from payzu_hub.models.error_response import ErrorResponse

# TODO update the JSON string below
json = "{}"
# create an instance of ErrorResponse from a JSON string
error_response_instance = ErrorResponse.from_json(json)
# print the JSON string representation of the object
print(ErrorResponse.to_json())

# convert the object into a dict
error_response_dict = error_response_instance.to_dict()
# create an instance of ErrorResponse from a dict
error_response_from_dict = ErrorResponse.from_dict(error_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


