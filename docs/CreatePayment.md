# CreatePayment


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**amount** | **int** | Valor da cobrança, inteiro positivo. &#x60;1500&#x60; &#x3D; R$ 15,00. Em centavos. | 
**method** | **str** | Meio de pagamento. Hoje só &#x60;PIX&#x60;. | 
**description** | **str** | Texto exibido para quem paga. | [optional] 
**external_ref** | **str** | Sua referência para a cobrança, única na conta. Repetir com os mesmos dados devolve a cobrança existente com &#x60;200&#x60;; com dados diferentes, &#x60;409&#x60;. | [optional] 
**customer** | [**CreatePaymentCustomer**](CreatePaymentCustomer.md) | Quem vai pagar. | 
**metadata** | **Dict[str, object]** | Objeto livre devolvido como veio nos webhooks &#x60;PAYMENT_*&#x60; desta cobrança. Até 20 chaves e 4 KB. | [optional] 
**expires_in** | **int** | Por quantos segundos o QR vale, de 300 (5 minutos) a 86400 (24 horas). Sem ele, a validade é a padrão da conta. A validade de fato sai em &#x60;expiresAt&#x60;. | [optional] 
**callback_url** | **str** | URL HTTPS pública que recebe todos os avisos desta operação, além dos endpoints cadastrados. Até 2048 caracteres. Exige o segredo de callback da conta. | [optional] 

## Example

```python
from payzu_hub.models.create_payment import CreatePayment

# TODO update the JSON string below
json = "{}"
# create an instance of CreatePayment from a JSON string
create_payment_instance = CreatePayment.from_json(json)
# print the JSON string representation of the object
print(CreatePayment.to_json())

# convert the object into a dict
create_payment_dict = create_payment_instance.to_dict()
# create an instance of CreatePayment from a dict
create_payment_from_dict = CreatePayment.from_dict(create_payment_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


