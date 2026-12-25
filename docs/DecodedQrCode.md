# DecodedQrCode


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**pix_key** | **str** | Chave Pix que o código carrega, inteira. &#x60;null&#x60; em código dinâmico. | 
**url** | **str** | Endereço do payload, em código dinâmico. &#x60;null&#x60; no estático. | 
**amount** | **int** | Valor fixado no código. &#x60;null&#x60; quando o pagador escolhe. Em centavos. | 
**merchant_name** | **str** | Nome escrito por quem gerou o código. Não é verificado. | 
**merchant_city** | **str** | Cidade escrita por quem gerou o código. Não é verificada. | 
**txid** | **str** | Identificador que o recebedor pôs no código. | 
**is_dynamic** | **bool** | &#x60;true&#x60; quando o código é de uso único. | 
**is_amount_fixed** | **bool** | &#x60;true&#x60; quando &#x60;amount&#x60; não é &#x60;null&#x60;. | 

## Example

```python
from payzu_hub.models.decoded_qr_code import DecodedQrCode

# TODO update the JSON string below
json = "{}"
# create an instance of DecodedQrCode from a JSON string
decoded_qr_code_instance = DecodedQrCode.from_json(json)
# print the JSON string representation of the object
print(DecodedQrCode.to_json())

# convert the object into a dict
decoded_qr_code_dict = decoded_qr_code_instance.to_dict()
# create an instance of DecodedQrCode from a dict
decoded_qr_code_from_dict = DecodedQrCode.from_dict(decoded_qr_code_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


