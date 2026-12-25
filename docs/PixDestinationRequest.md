# PixDestinationRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**pix_key** | **str** | Chave Pix a consultar. Envie &#x60;pixKey&#x60; ou &#x60;brCode&#x60;, nunca os dois. | [optional] 
**pix_key_type** | **str** | Tipo da chave. Só com &#x60;pixKey&#x60;. | [optional] 
**br_code** | **str** | Pix copia e cola a consultar. | [optional] 

## Example

```python
from payzu_hub.models.pix_destination_request import PixDestinationRequest

# TODO update the JSON string below
json = "{}"
# create an instance of PixDestinationRequest from a JSON string
pix_destination_request_instance = PixDestinationRequest.from_json(json)
# print the JSON string representation of the object
print(PixDestinationRequest.to_json())

# convert the object into a dict
pix_destination_request_dict = pix_destination_request_instance.to_dict()
# create an instance of PixDestinationRequest from a dict
pix_destination_request_from_dict = PixDestinationRequest.from_dict(pix_destination_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


