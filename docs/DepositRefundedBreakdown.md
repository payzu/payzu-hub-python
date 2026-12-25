# DepositRefundedBreakdown


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**refunds** | **int** | Devoluções concluídas que você pediu, em centavos. | 
**infractions** | **int** | Infrações MED encerradas a favor do pagador, em centavos. | 

## Example

```python
from payzu_hub.models.deposit_refunded_breakdown import DepositRefundedBreakdown

# TODO update the JSON string below
json = "{}"
# create an instance of DepositRefundedBreakdown from a JSON string
deposit_refunded_breakdown_instance = DepositRefundedBreakdown.from_json(json)
# print the JSON string representation of the object
print(DepositRefundedBreakdown.to_json())

# convert the object into a dict
deposit_refunded_breakdown_dict = deposit_refunded_breakdown_instance.to_dict()
# create an instance of DepositRefundedBreakdown from a dict
deposit_refunded_breakdown_from_dict = DepositRefundedBreakdown.from_dict(deposit_refunded_breakdown_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


