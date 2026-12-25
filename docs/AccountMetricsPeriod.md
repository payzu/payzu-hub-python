# AccountMetricsPeriod

Período efetivamente usado.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**var_from** | **datetime** | Primeiro instante contado. | 
**to** | **datetime** | Último instante contado. | 

## Example

```python
from payzu_hub.models.account_metrics_period import AccountMetricsPeriod

# TODO update the JSON string below
json = "{}"
# create an instance of AccountMetricsPeriod from a JSON string
account_metrics_period_instance = AccountMetricsPeriod.from_json(json)
# print the JSON string representation of the object
print(AccountMetricsPeriod.to_json())

# convert the object into a dict
account_metrics_period_dict = account_metrics_period_instance.to_dict()
# create an instance of AccountMetricsPeriod from a dict
account_metrics_period_from_dict = AccountMetricsPeriod.from_dict(account_metrics_period_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


