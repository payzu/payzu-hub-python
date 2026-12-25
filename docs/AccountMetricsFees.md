# AccountMetricsFees

Tarifas do período, somadas sobre todos os blocos.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**total** | **int** | Soma do &#x60;feeAmount&#x60; de &#x60;rails&#x60;, &#x60;withdrawals&#x60;, &#x60;deposits&#x60;, &#x60;refunds&#x60; e &#x60;infractions&#x60;, em centavos. | 

## Example

```python
from payzu_hub.models.account_metrics_fees import AccountMetricsFees

# TODO update the JSON string below
json = "{}"
# create an instance of AccountMetricsFees from a JSON string
account_metrics_fees_instance = AccountMetricsFees.from_json(json)
# print the JSON string representation of the object
print(AccountMetricsFees.to_json())

# convert the object into a dict
account_metrics_fees_dict = account_metrics_fees_instance.to_dict()
# create an instance of AccountMetricsFees from a dict
account_metrics_fees_from_dict = AccountMetricsFees.from_dict(account_metrics_fees_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


