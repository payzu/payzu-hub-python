# DailyLimit


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**limit** | **int** | Teto diário. &#x60;null&#x60; é sem teto; &#x60;0&#x60; bloqueia toda operação. Em centavos. | 
**used** | **int** | Quanto do teto já foi usado hoje, no horário de Brasília. Sem teto, &#x60;0&#x60;. Em centavos. | 

## Example

```python
from payzu_hub.models.daily_limit import DailyLimit

# TODO update the JSON string below
json = "{}"
# create an instance of DailyLimit from a JSON string
daily_limit_instance = DailyLimit.from_json(json)
# print the JSON string representation of the object
print(DailyLimit.to_json())

# convert the object into a dict
daily_limit_dict = daily_limit_instance.to_dict()
# create an instance of DailyLimit from a dict
daily_limit_from_dict = DailyLimit.from_dict(daily_limit_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


