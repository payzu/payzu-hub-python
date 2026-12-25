# CreateWithdraw


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**amount** | **int** | Valor que chega ao destino. A tarifa é somada por cima. Em centavos. | 
**pix_key** | **str** | Chave Pix de destino. | 
**pix_key_type** | **str** | Tipo da chave. Conferido contra a chave; sem ele, o tipo é deduzido do formato, e 11 dígitos podem ser CPF ou celular. | [optional] 
**comment** | **str** | Texto enviado ao destinatário, quando o banco dele exibe. | [optional] 
**callback_url** | **str** | URL HTTPS pública que recebe todos os avisos desta operação, além dos endpoints cadastrados. Até 2048 caracteres. Exige o segredo de callback da conta. | [optional] 
**external_ref** | **str** | Sua referência para o saque, retornada na resposta, nas consultas e nos avisos &#x60;WITHDRAW_CREATED&#x60;, &#x60;WITHDRAW_COMPLETED&#x60; e &#x60;WITHDRAW_FAILED&#x60;. Não é única: repetir a referência em outro pedido cria outro saque. | [optional] 
**metadata** | **Dict[str, object]** | Objeto livre, retornado como veio na resposta, nas consultas e nos avisos &#x60;WITHDRAW_CREATED&#x60;, &#x60;WITHDRAW_COMPLETED&#x60; e &#x60;WITHDRAW_FAILED&#x60;. Até 20 chaves e 4 KB. | [optional] 

## Example

```python
from payzu_hub.models.create_withdraw import CreateWithdraw

# TODO update the JSON string below
json = "{}"
# create an instance of CreateWithdraw from a JSON string
create_withdraw_instance = CreateWithdraw.from_json(json)
# print the JSON string representation of the object
print(CreateWithdraw.to_json())

# convert the object into a dict
create_withdraw_dict = create_withdraw_instance.to_dict()
# create an instance of CreateWithdraw from a dict
create_withdraw_from_dict = CreateWithdraw.from_dict(create_withdraw_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


