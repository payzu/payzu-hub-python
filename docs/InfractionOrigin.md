# InfractionOrigin

Operação contestada.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**kind** | **str** | &#x60;PAYMENT&#x60;: cobrança. &#x60;DEPOSIT&#x60;: Pix recebido sem cobrança. | 
**amount** | **int** | Valor recebido. Em centavos. | 
**paid_at** | **datetime** | Quando foi recebido. | 
**payer_name** | **str** | Numa cobrança, o cliente informado; num depósito, o pagador informado pelo banco. | 
**payer_document** | **str** | CPF mascarado ou CNPJ formatado. | 
**payment_id** | **str** | Identificador da cobrança contestada: o mesmo &#x60;id&#x60; que a API retorna e o &#x60;paymentId&#x60; dos avisos. &#x60;null&#x60; quando a origem é um depósito. | 
**deposit_id** | **str** | Identificador do depósito contestado, o mesmo do aviso &#x60;DEPOSIT_RECEIVED&#x60;. &#x60;null&#x60; quando a origem é uma cobrança. | 

## Example

```python
from payzu_hub.models.infraction_origin import InfractionOrigin

# TODO update the JSON string below
json = "{}"
# create an instance of InfractionOrigin from a JSON string
infraction_origin_instance = InfractionOrigin.from_json(json)
# print the JSON string representation of the object
print(InfractionOrigin.to_json())

# convert the object into a dict
infraction_origin_dict = infraction_origin_instance.to_dict()
# create an instance of InfractionOrigin from a dict
infraction_origin_from_dict = InfractionOrigin.from_dict(infraction_origin_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


