# MerchantAccountBank

Instituição onde a conta está aberta.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** | Nome da instituição. | 
**ispb** | **str** | ISPB da instituição, com 8 dígitos. | 

## Example

```python
from payzu_hub.models.merchant_account_bank import MerchantAccountBank

# TODO update the JSON string below
json = "{}"
# create an instance of MerchantAccountBank from a JSON string
merchant_account_bank_instance = MerchantAccountBank.from_json(json)
# print the JSON string representation of the object
print(MerchantAccountBank.to_json())

# convert the object into a dict
merchant_account_bank_dict = merchant_account_bank_instance.to_dict()
# create an instance of MerchantAccountBank from a dict
merchant_account_bank_from_dict = MerchantAccountBank.from_dict(merchant_account_bank_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


