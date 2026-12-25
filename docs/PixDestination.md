# PixDestination


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**source** | **str** | O que foi consultado: &#x60;PIX_KEY&#x60; ou &#x60;BR_CODE&#x60;. | 
**pix_key** | **str** | Chave de destino. CPF, e-mail e telefone saem mascarados; CNPJ e chave aleatória, legíveis. | 
**pix_key_type** | **str** | Tipo da chave, deduzido do formato. &#x60;null&#x60; quando o formato não é reconhecido. | 
**holder** | [**PixDestinationHolder**](PixDestinationHolder.md) | Titular da chave. &#x60;null&#x60; quando não há nome nem documento. | 
**bank** | [**WithdrawBank**](WithdrawBank.md) | Instituição de destino. &#x60;null&#x60; quando a consulta ao DICT não aconteceu ou não trouxe nada. | 
**branch** | **str** | Agência de destino. &#x60;null&#x60; quando não informada. | 
**account_number** | **str** | Conta de destino, com os quatro últimos dígitos visíveis. &#x60;null&#x60; quando não informada. | 
**amount** | **int** | Valor fixado no código. Sempre &#x60;null&#x60; para chave. Em centavos. | 
**is_amount_fixed** | **bool** | &#x60;true&#x60; quando &#x60;amount&#x60; não é &#x60;null&#x60;. | 
**is_verified** | **bool** | &#x60;true&#x60; quando o nome veio do DICT; &#x60;false&#x60; quando veio do próprio QR Code. | 

## Example

```python
from payzu_hub.models.pix_destination import PixDestination

# TODO update the JSON string below
json = "{}"
# create an instance of PixDestination from a JSON string
pix_destination_instance = PixDestination.from_json(json)
# print the JSON string representation of the object
print(PixDestination.to_json())

# convert the object into a dict
pix_destination_dict = pix_destination_instance.to_dict()
# create an instance of PixDestination from a dict
pix_destination_from_dict = PixDestination.from_dict(pix_destination_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


