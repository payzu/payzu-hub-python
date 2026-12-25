# CreateInternalTransferDestinationAccount

A conta PayZu que recebe, pela agência e pelo número.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**branch** | **str** | Agência da conta de destino: até 4 dígitos, sem o verificador. Zeros à esquerda são opcionais. | 
**number** | **str** | Número da conta de destino: até 20 dígitos, com o verificador opcional depois de um hífen. Zeros à esquerda são opcionais. | 

## Example

```python
from payzu_hub.models.create_internal_transfer_destination_account import CreateInternalTransferDestinationAccount

# TODO update the JSON string below
json = "{}"
# create an instance of CreateInternalTransferDestinationAccount from a JSON string
create_internal_transfer_destination_account_instance = CreateInternalTransferDestinationAccount.from_json(json)
# print the JSON string representation of the object
print(CreateInternalTransferDestinationAccount.to_json())

# convert the object into a dict
create_internal_transfer_destination_account_dict = create_internal_transfer_destination_account_instance.to_dict()
# create an instance of CreateInternalTransferDestinationAccount from a dict
create_internal_transfer_destination_account_from_dict = CreateInternalTransferDestinationAccount.from_dict(create_internal_transfer_destination_account_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


