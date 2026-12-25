# AccountLimitsInfraction

Contestação MED.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**fee_fixed** | **int** | Parte fixa da taxa de análise de contestação improcedente. Em centavos. | 
**fee_percentage** | **int** | Parte percentual da taxa de análise, em basis points. | 
**blocks_balance** | **bool** | Se o valor contestado sai do disponível enquanto a análise corre. | 

## Example

```python
from payzu_hub.models.account_limits_infraction import AccountLimitsInfraction

# TODO update the JSON string below
json = "{}"
# create an instance of AccountLimitsInfraction from a JSON string
account_limits_infraction_instance = AccountLimitsInfraction.from_json(json)
# print the JSON string representation of the object
print(AccountLimitsInfraction.to_json())

# convert the object into a dict
account_limits_infraction_dict = account_limits_infraction_instance.to_dict()
# create an instance of AccountLimitsInfraction from a dict
account_limits_infraction_from_dict = AccountLimitsInfraction.from_dict(account_limits_infraction_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


