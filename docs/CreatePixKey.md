# CreatePixKey


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | **str** | Tipo da chave. O banco parceiro cria &#x60;EVP&#x60; e &#x60;CNPJ&#x60;; a de &#x60;CPF&#x60; depende do banco parceiro da conta. | 
**key** | **str** | Valor da chave. Obrigatório, exceto em &#x60;EVP&#x60;, em que não deve ser enviado. CPF e CNPJ precisam ser do titular da conta. | [optional] 

## Example

```python
from payzu_hub.models.create_pix_key import CreatePixKey

# TODO update the JSON string below
json = "{}"
# create an instance of CreatePixKey from a JSON string
create_pix_key_instance = CreatePixKey.from_json(json)
# print the JSON string representation of the object
print(CreatePixKey.to_json())

# convert the object into a dict
create_pix_key_dict = create_pix_key_instance.to_dict()
# create an instance of CreatePixKey from a dict
create_pix_key_from_dict = CreatePixKey.from_dict(create_pix_key_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


