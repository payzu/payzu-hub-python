# PixDestinationHolder


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** | Nome do titular, por extenso. | 
**document** | **str** | CPF mascarado ou CNPJ formatado. | 

## Example

```python
from payzu_hub.models.pix_destination_holder import PixDestinationHolder

# TODO update the JSON string below
json = "{}"
# create an instance of PixDestinationHolder from a JSON string
pix_destination_holder_instance = PixDestinationHolder.from_json(json)
# print the JSON string representation of the object
print(PixDestinationHolder.to_json())

# convert the object into a dict
pix_destination_holder_dict = pix_destination_holder_instance.to_dict()
# create an instance of PixDestinationHolder from a dict
pix_destination_holder_from_dict = PixDestinationHolder.from_dict(pix_destination_holder_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


