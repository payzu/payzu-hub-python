# WithdrawBank


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** | Nome da instituição. &#x60;null&#x60; quando não informado. | 
**ispb** | **str** | ISPB da instituição, com oito dígitos. &#x60;null&#x60; quando não informado. | 

## Example

```python
from payzu_hub.models.withdraw_bank import WithdrawBank

# TODO update the JSON string below
json = "{}"
# create an instance of WithdrawBank from a JSON string
withdraw_bank_instance = WithdrawBank.from_json(json)
# print the JSON string representation of the object
print(WithdrawBank.to_json())

# convert the object into a dict
withdraw_bank_dict = withdraw_bank_instance.to_dict()
# create an instance of WithdrawBank from a dict
withdraw_bank_from_dict = WithdrawBank.from_dict(withdraw_bank_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


