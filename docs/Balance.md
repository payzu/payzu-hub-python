# Balance


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**total** | **int** | &#x60;available + blocked&#x60;. Em centavos. | 
**available** | **int** | Saldo disponível para saque, pagamento de QR Code e estorno. É o total das linhas do extrato. Em centavos. | 
**blocked** | **int** | Saldo na conta que não pode ser usado: a soma dos três campos abaixo. Em centavos. | 
**blocked_by_security** | **int** | Preso por contestação MED em andamento e por outros bloqueios que não são de saque nem de estorno, como a reserva de uma transferência sem desfecho. Em centavos. | 
**blocked_by_withdraw** | **int** | Preso por saque em andamento. Em centavos. | 
**blocked_by_refund** | **int** | Preso por estorno em andamento. Em centavos. | 
**synced_at** | **datetime** | Instante da resposta. | 

## Example

```python
from payzu_hub.models.balance import Balance

# TODO update the JSON string below
json = "{}"
# create an instance of Balance from a JSON string
balance_instance = Balance.from_json(json)
# print the JSON string representation of the object
print(Balance.to_json())

# convert the object into a dict
balance_dict = balance_instance.to_dict()
# create an instance of Balance from a dict
balance_from_dict = Balance.from_dict(balance_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


