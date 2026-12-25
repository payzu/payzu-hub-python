# AccountMetrics


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**period** | [**AccountMetricsPeriod**](AccountMetricsPeriod.md) | Período efetivamente usado. | 
**rails** | [**List[RailMetrics]**](RailMetrics.md) | Um item por meio de pagamento da conta com números no período. | 
**withdrawals** | [**AccountMetricsWithdrawals**](AccountMetricsWithdrawals.md) | Saques do período que não falharam. | 
**deposits** | [**AccountMetricsWithdrawals**](AccountMetricsWithdrawals.md) | Pix recebidos sem cobrança, pela data em que caíram. | 
**refunds** | [**AccountMetricsWithdrawals**](AccountMetricsWithdrawals.md) | Devoluções concluídas no período, de cobrança e de depósito, pela data em que concluíram. | 
**infractions** | [**AccountMetricsWithdrawals**](AccountMetricsWithdrawals.md) | Infrações MED encerradas no período, pela data do desfecho. As canceladas não contam. | 
**fees** | [**AccountMetricsFees**](AccountMetricsFees.md) | Tarifas do período, somadas sobre todos os blocos. | 
**pix_inflow** | [**AccountMetricsWithdrawals**](AccountMetricsWithdrawals.md) | Tudo o que entrou por Pix: cobranças pagas e depósitos. &#x60;null&#x60; quando a conta não tem Pix. | 

## Example

```python
from payzu_hub.models.account_metrics import AccountMetrics

# TODO update the JSON string below
json = "{}"
# create an instance of AccountMetrics from a JSON string
account_metrics_instance = AccountMetrics.from_json(json)
# print the JSON string representation of the object
print(AccountMetrics.to_json())

# convert the object into a dict
account_metrics_dict = account_metrics_instance.to_dict()
# create an instance of AccountMetrics from a dict
account_metrics_from_dict = AccountMetrics.from_dict(account_metrics_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


