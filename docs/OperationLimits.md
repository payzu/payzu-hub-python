# OperationLimits


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ticket_min** | **int** | Menor valor por operação. Em centavos. | 
**ticket_max** | **int** | Maior valor por operação. Em centavos. | 
**fee_fixed** | **int** | Parte fixa da tarifa. Em centavos. | 
**fee_percentage** | **int** | Parte percentual da tarifa, em basis points (&#x60;150&#x60; &#x3D; 1,5%). | 

## Example

```python
from payzu_hub.models.operation_limits import OperationLimits

# TODO update the JSON string below
json = "{}"
# create an instance of OperationLimits from a JSON string
operation_limits_instance = OperationLimits.from_json(json)
# print the JSON string representation of the object
print(OperationLimits.to_json())

# convert the object into a dict
operation_limits_dict = operation_limits_instance.to_dict()
# create an instance of OperationLimits from a dict
operation_limits_from_dict = OperationLimits.from_dict(operation_limits_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


