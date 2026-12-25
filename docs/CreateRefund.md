# CreateRefund


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**amount** | **int** | Valor a devolver. Sem ele, devolve o que resta. Em centavos. | [optional] 

## Example

```python
from payzu_hub.models.create_refund import CreateRefund

# TODO update the JSON string below
json = "{}"
# create an instance of CreateRefund from a JSON string
create_refund_instance = CreateRefund.from_json(json)
# print the JSON string representation of the object
print(CreateRefund.to_json())

# convert the object into a dict
create_refund_dict = create_refund_instance.to_dict()
# create an instance of CreateRefund from a dict
create_refund_from_dict = CreateRefund.from_dict(create_refund_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


