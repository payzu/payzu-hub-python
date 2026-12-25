# OAuthTokenRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**grant_type** | **str** | Sempre &#x60;client_credentials&#x60;. | 
**client_id** | **str** | &#x60;client_id&#x60; da credencial. Alternativa ao header &#x60;Authorization: Basic&#x60;; o header tem precedência. | [optional] 
**client_secret** | **str** | &#x60;client_secret&#x60; da credencial. Alternativa ao header &#x60;Authorization: Basic&#x60;. | [optional] 

## Example

```python
from payzu_hub.models.o_auth_token_request import OAuthTokenRequest

# TODO update the JSON string below
json = "{}"
# create an instance of OAuthTokenRequest from a JSON string
o_auth_token_request_instance = OAuthTokenRequest.from_json(json)
# print the JSON string representation of the object
print(OAuthTokenRequest.to_json())

# convert the object into a dict
o_auth_token_request_dict = o_auth_token_request_instance.to_dict()
# create an instance of OAuthTokenRequest from a dict
o_auth_token_request_from_dict = OAuthTokenRequest.from_dict(o_auth_token_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


