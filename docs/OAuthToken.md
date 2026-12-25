# OAuthToken


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**access_token** | **str** | Token de acesso. Vai no header &#x60;Authorization: Bearer&#x60; das demais rotas. | 
**token_type** | **str** | Sempre &#x60;Bearer&#x60;. | 
**expires_in** | **int** | Validade do token, em segundos. | 
**scope** | **str** | Escopos da credencial, separados por espaço. | 

## Example

```python
from payzu_hub.models.o_auth_token import OAuthToken

# TODO update the JSON string below
json = "{}"
# create an instance of OAuthToken from a JSON string
o_auth_token_instance = OAuthToken.from_json(json)
# print the JSON string representation of the object
print(OAuthToken.to_json())

# convert the object into a dict
o_auth_token_dict = o_auth_token_instance.to_dict()
# create an instance of OAuthToken from a dict
o_auth_token_from_dict = OAuthToken.from_dict(o_auth_token_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


