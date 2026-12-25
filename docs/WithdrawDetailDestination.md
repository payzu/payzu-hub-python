# WithdrawDetailDestination

Destino do saque.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**pix_key** | **str** | Chave de destino, mascarada: CPF, e-mail e telefone saem mascarados; CNPJ e chave aleatória, legíveis. | 
**pix_key_type** | **str** | Tipo da chave, deduzido do formato. | 
**bank** | [**WithdrawBank**](WithdrawBank.md) | Instituição de destino. &#x60;null&#x60; quando não informada. | 

## Example

```python
from payzu_hub.models.withdraw_detail_destination import WithdrawDetailDestination

# TODO update the JSON string below
json = "{}"
# create an instance of WithdrawDetailDestination from a JSON string
withdraw_detail_destination_instance = WithdrawDetailDestination.from_json(json)
# print the JSON string representation of the object
print(WithdrawDetailDestination.to_json())

# convert the object into a dict
withdraw_detail_destination_dict = withdraw_detail_destination_instance.to_dict()
# create an instance of WithdrawDetailDestination from a dict
withdraw_detail_destination_from_dict = WithdrawDetailDestination.from_dict(withdraw_detail_destination_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


