# PayQrCode


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**br_code** | **str** | Pix copia e cola, completo, como foi lido. | 
**amount** | **int** | Valor a pagar. Obrigatório quando o código não fixa valor. Quando fixa, informe o valor conferido: diferente do valor do código na hora do pagamento é recusado, e o valor de um código dinâmico pode mudar depois da leitura. Em centavos. | [optional] 
**comment** | **str** | Texto enviado ao recebedor. Sem ele, vai o nome do recebedor que está no código. | [optional] 
**callback_url** | **str** | URL HTTPS pública que recebe todos os avisos desta operação, além dos endpoints cadastrados. Até 2048 caracteres. Exige o segredo de callback da conta. | [optional] 
**external_ref** | **str** | Sua referência para o pagamento, retornada na resposta, nas consultas e nos avisos &#x60;WITHDRAW_CREATED&#x60;, &#x60;WITHDRAW_COMPLETED&#x60; e &#x60;WITHDRAW_FAILED&#x60;. Não é única: repetir a referência em outro pedido cria outro pagamento. | [optional] 
**metadata** | **Dict[str, object]** | Objeto livre, retornado como veio na resposta, nas consultas e nos avisos &#x60;WITHDRAW_CREATED&#x60;, &#x60;WITHDRAW_COMPLETED&#x60; e &#x60;WITHDRAW_FAILED&#x60;. Até 20 chaves e 4 KB. | [optional] 

## Example

```python
from payzu_hub.models.pay_qr_code import PayQrCode

# TODO update the JSON string below
json = "{}"
# create an instance of PayQrCode from a JSON string
pay_qr_code_instance = PayQrCode.from_json(json)
# print the JSON string representation of the object
print(PayQrCode.to_json())

# convert the object into a dict
pay_qr_code_dict = pay_qr_code_instance.to_dict()
# create an instance of PayQrCode from a dict
pay_qr_code_from_dict = PayQrCode.from_dict(pay_qr_code_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


