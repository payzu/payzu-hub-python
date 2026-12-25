# AccountLimits


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**payment** | [**OperationLimits**](OperationLimits.md) | Cobrança. | 
**withdraw** | [**OperationLimits**](OperationLimits.md) | Saque para chave. O mínimo e o máximo valem para toda saída por Pix. | 
**external_payment** | [**OperationLimits**](OperationLimits.md) | Pagamento de QR Code: limites do saque, com tarifa própria. | 
**refund** | [**OperationLimits**](OperationLimits.md) | Estorno e devolução de depósito. O máximo por operação é o do saque; o mínimo não é conferido. | 
**internal_transfer** | [**OperationLimits**](OperationLimits.md) | Transferência entre contas PayZu. | 
**daily_withdraw** | [**DailyLimit**](DailyLimit.md) | Teto diário das saídas por Pix. | 
**daily_internal_transfer** | [**DailyLimit**](DailyLimit.md) | Teto diário das transferências entre contas. | 
**infraction** | [**AccountLimitsInfraction**](AccountLimitsInfraction.md) | Contestação MED. | 

## Example

```python
from payzu_hub.models.account_limits import AccountLimits

# TODO update the JSON string below
json = "{}"
# create an instance of AccountLimits from a JSON string
account_limits_instance = AccountLimits.from_json(json)
# print the JSON string representation of the object
print(AccountLimits.to_json())

# convert the object into a dict
account_limits_dict = account_limits_instance.to_dict()
# create an instance of AccountLimits from a dict
account_limits_from_dict = AccountLimits.from_dict(account_limits_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


