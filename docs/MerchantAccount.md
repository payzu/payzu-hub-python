# MerchantAccount


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | Identificador da conta, o mesmo accountId dos avisos. | 
**status** | **str** | Situação operacional da conta. | 
**blocked_operations** | **List[str]** | Operações recusadas enquanto houver bloqueio do banco parceiro. | 
**held_by_staff** | **bool** | Indica se a PayZu retém a conta para análise. | 
**holder** | [**MerchantAccountHolder**](MerchantAccountHolder.md) | Titular da conta. | 
**bank** | [**MerchantAccountBank**](MerchantAccountBank.md) | Instituição onde a conta está aberta. | 
**branch** | **str** | Agência da conta. | 
**number** | **str** | Número da conta. | 

## Example

```python
from payzu_hub.models.merchant_account import MerchantAccount

# TODO update the JSON string below
json = "{}"
# create an instance of MerchantAccount from a JSON string
merchant_account_instance = MerchantAccount.from_json(json)
# print the JSON string representation of the object
print(MerchantAccount.to_json())

# convert the object into a dict
merchant_account_dict = merchant_account_instance.to_dict()
# create an instance of MerchantAccount from a dict
merchant_account_from_dict = MerchantAccount.from_dict(merchant_account_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


