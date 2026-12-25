# PaymentList


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**data** | [**List[PaymentListItem]**](PaymentListItem.md) | Cobranças da conta, da mais recente para a mais antiga. | 
**next_cursor** | **str** | Cursor da próxima página. Ausente na última página. | [optional] 

## Example

```python
from payzu_hub.models.payment_list import PaymentList

# TODO update the JSON string below
json = "{}"
# create an instance of PaymentList from a JSON string
payment_list_instance = PaymentList.from_json(json)
# print the JSON string representation of the object
print(PaymentList.to_json())

# convert the object into a dict
payment_list_dict = payment_list_instance.to_dict()
# create an instance of PaymentList from a dict
payment_list_from_dict = PaymentList.from_dict(payment_list_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


