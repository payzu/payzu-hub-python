# InfractionList


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**data** | [**List[Infraction]**](Infraction.md) | Contestações da conta, pela data de abertura, da mais recente para a mais antiga. | 
**next_cursor** | **str** | Cursor da próxima página. Ausente na última página. | [optional] 

## Example

```python
from payzu_hub.models.infraction_list import InfractionList

# TODO update the JSON string below
json = "{}"
# create an instance of InfractionList from a JSON string
infraction_list_instance = InfractionList.from_json(json)
# print the JSON string representation of the object
print(InfractionList.to_json())

# convert the object into a dict
infraction_list_dict = infraction_list_instance.to_dict()
# create an instance of InfractionList from a dict
infraction_list_from_dict = InfractionList.from_dict(infraction_list_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


