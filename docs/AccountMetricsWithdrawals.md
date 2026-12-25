# AccountMetricsWithdrawals

Saques do período que não falharam.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**count** | **int** | Saques do período que não falharam. | 
**amount** | **int** | Total debitado por eles, com a tarifa, em centavos. | 
**fee_amount** | **int** | Tarifa deles, em centavos. | 
**net_amount** | **int** | &#x60;amount − feeAmount&#x60;: o que chegou ao destino, em centavos. | 

## Example

```python
from payzu_hub.models.account_metrics_withdrawals import AccountMetricsWithdrawals

# TODO update the JSON string below
json = "{}"
# create an instance of AccountMetricsWithdrawals from a JSON string
account_metrics_withdrawals_instance = AccountMetricsWithdrawals.from_json(json)
# print the JSON string representation of the object
print(AccountMetricsWithdrawals.to_json())

# convert the object into a dict
account_metrics_withdrawals_dict = account_metrics_withdrawals_instance.to_dict()
# create an instance of AccountMetricsWithdrawals from a dict
account_metrics_withdrawals_from_dict = AccountMetricsWithdrawals.from_dict(account_metrics_withdrawals_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


