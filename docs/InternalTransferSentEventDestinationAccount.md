# InternalTransferSentEventDestinationAccount

Agência e número da conta que recebeu.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**branch** | **str** | Agência da conta. | 
**number** | **str** | Número da conta. | 

## Example

```python
from payzu_hub.models.internal_transfer_sent_event_destination_account import InternalTransferSentEventDestinationAccount

# TODO update the JSON string below
json = "{}"
# create an instance of InternalTransferSentEventDestinationAccount from a JSON string
internal_transfer_sent_event_destination_account_instance = InternalTransferSentEventDestinationAccount.from_json(json)
# print the JSON string representation of the object
print(InternalTransferSentEventDestinationAccount.to_json())

# convert the object into a dict
internal_transfer_sent_event_destination_account_dict = internal_transfer_sent_event_destination_account_instance.to_dict()
# create an instance of InternalTransferSentEventDestinationAccount from a dict
internal_transfer_sent_event_destination_account_from_dict = InternalTransferSentEventDestinationAccount.from_dict(internal_transfer_sent_event_destination_account_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


