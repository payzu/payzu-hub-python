# PixKey


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | Identificador da chave. É o que vai nas rotas de apagar e de definir a padrão. | 
**key** | **str** | Valor da chave, inteiro. | 
**type** | **str** | Tipo da chave. | 
**is_default** | **bool** | Se é a chave padrão da conta. | 
**created_at** | **datetime** | Data e hora em ISO 8601, UTC. | 
**updated_at** | **datetime** | Data e hora em ISO 8601, UTC. | 
**account** | [**PixKeyAccount**](PixKeyAccount.md) | Conta onde a chave foi criada. | 

## Example

```python
from payzu_hub.models.pix_key import PixKey

# TODO update the JSON string below
json = "{}"
# create an instance of PixKey from a JSON string
pix_key_instance = PixKey.from_json(json)
# print the JSON string representation of the object
print(PixKey.to_json())

# convert the object into a dict
pix_key_dict = pix_key_instance.to_dict()
# create an instance of PixKey from a dict
pix_key_from_dict = PixKey.from_dict(pix_key_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


