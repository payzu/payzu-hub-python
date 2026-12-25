# payzu_hub.AuthenticationApi

All URIs are relative to *https://api.hub.payzu.com.br/api/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**post_oauth_token**](AuthenticationApi.md#post_oauth_token) | **POST** /oauth/token | Obter token de acesso


# **post_oauth_token**
> OAuthToken post_oauth_token(o_auth_token_request)

Obter token de acesso

Troca `client_id` e `client_secret` por um token de 15 minutos. A credencial vai no header `Authorization: Basic` ou no corpo, em `application/x-www-form-urlencoded` ou JSON. A rota limita as trocas por `client_id` e IP. A lista de IPs da credencial vale aqui também.

### Example

* Basic Authentication (BasicAuth):

```python
import payzu_hub
from payzu_hub.models.o_auth_token import OAuthToken
from payzu_hub.models.o_auth_token_request import OAuthTokenRequest
from payzu_hub.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.hub.payzu.com.br/api/v1
# See configuration.py for a list of all supported configuration parameters.
configuration = payzu_hub.Configuration(
    host = "https://api.hub.payzu.com.br/api/v1"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure HTTP basic authorization: BasicAuth
configuration = payzu_hub.Configuration(
    username = os.environ["USERNAME"],
    password = os.environ["PASSWORD"]
)

# Enter a context with an instance of the API client
with payzu_hub.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = payzu_hub.AuthenticationApi(api_client)
    o_auth_token_request = {"grant_type":"client_credentials"} # OAuthTokenRequest | 

    try:
        # Obter token de acesso
        api_response = api_instance.post_oauth_token(o_auth_token_request)
        print("The response of AuthenticationApi->post_oauth_token:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AuthenticationApi->post_oauth_token: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **o_auth_token_request** | [**OAuthTokenRequest**](OAuthTokenRequest.md)|  | 

### Return type

[**OAuthToken**](OAuthToken.md)

### Authorization

[BasicAuth](../README.md#BasicAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Token emitido. |  -  |
**400** | Requisição inválida. |  -  |
**401** | Credencial ausente, inválida ou expirada. |  -  |
**403** | Sem permissão: escopo, IP ou operação desabilitada. |  -  |
**413** | Corpo da requisição acima de 1 MiB. |  -  |
**429** | Cota de requisições excedida. |  * Retry-After - Segundos até poder repetir. <br>  |
**500** | Erro interno do servidor. |  -  |
**503** | Serviço de consulta ou limitador indisponível; nada foi feito. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

