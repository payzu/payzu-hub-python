# PixKeyAccount

Conta onde a chave foi criada.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**bank** | [**WithdrawBank**](WithdrawBank.md) | Instituição da conta. | 
**branch** | **str** | Agência da conta. &#x60;null&#x60; enquanto o banco parceiro não informou. | 
**number** | **str** | Número da conta, completo. &#x60;null&#x60; enquanto o banco parceiro não informou. | 

## Example

```python
from payzu_hub.models.pix_key_account import PixKeyAccount

# TODO update the JSON string below
json = "{}"
# create an instance of PixKeyAccount from a JSON string
pix_key_account_instance = PixKeyAccount.from_json(json)
# print the JSON string representation of the object
print(PixKeyAccount.to_json())

# convert the object into a dict
pix_key_account_dict = pix_key_account_instance.to_dict()
# create an instance of PixKeyAccount from a dict
pix_key_account_from_dict = PixKeyAccount.from_dict(pix_key_account_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


