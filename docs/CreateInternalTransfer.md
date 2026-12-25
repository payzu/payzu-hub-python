# CreateInternalTransfer


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**amount** | **int** | Valor que chega ao destino. A tarifa é somada por cima. Em centavos. | 
**destination_account** | [**CreateInternalTransferDestinationAccount**](CreateInternalTransferDestinationAccount.md) | A conta PayZu que recebe, pela agência e pelo número. | 
**comment** | **str** | Texto que aparece no comprovante. | [optional] 
**callback_url** | **str** | URL HTTPS pública que recebe todos os avisos desta operação, além dos endpoints cadastrados. Até 2048 caracteres. Exige o segredo de callback da conta. O aviso &#x60;INTERNAL_TRANSFER_RECEIVED&#x60;, da conta de destino, não vai para ela. | [optional] 
**external_ref** | **str** | Sua referência para a transferência, retornada na resposta, nas consultas e no aviso &#x60;INTERNAL_TRANSFER_SENT&#x60;. Não é única: repetir a referência em outro pedido cria outra transferência. A conta de destino não a vê. | [optional] 
**metadata** | **Dict[str, object]** | Objeto livre, retornado como veio na resposta, nas consultas e no aviso &#x60;INTERNAL_TRANSFER_SENT&#x60;. Até 20 chaves e 4 KB. A conta de destino não o vê. | [optional] 

## Example

```python
from payzu_hub.models.create_internal_transfer import CreateInternalTransfer

# TODO update the JSON string below
json = "{}"
# create an instance of CreateInternalTransfer from a JSON string
create_internal_transfer_instance = CreateInternalTransfer.from_json(json)
# print the JSON string representation of the object
print(CreateInternalTransfer.to_json())

# convert the object into a dict
create_internal_transfer_dict = create_internal_transfer_instance.to_dict()
# create an instance of CreateInternalTransfer from a dict
create_internal_transfer_from_dict = CreateInternalTransfer.from_dict(create_internal_transfer_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


