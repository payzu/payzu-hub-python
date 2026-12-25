# MerchantAccountHolder


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** | Razão social ou nome do titular. | 
**document** | **str** | CNPJ formatado ou CPF mascarado do titular. | 

## Example

```python
from payzu_hub.models.merchant_account_holder import MerchantAccountHolder

# TODO update the JSON string below
json = "{}"
# create an instance of MerchantAccountHolder from a JSON string
merchant_account_holder_instance = MerchantAccountHolder.from_json(json)
# print the JSON string representation of the object
print(MerchantAccountHolder.to_json())

# convert the object into a dict
merchant_account_holder_dict = merchant_account_holder_instance.to_dict()
# create an instance of MerchantAccountHolder from a dict
merchant_account_holder_from_dict = MerchantAccountHolder.from_dict(merchant_account_holder_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


