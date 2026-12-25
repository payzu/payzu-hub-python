# payzu_hub.PixKeysApi

All URIs are relative to *https://api.hub.payzu.com.br/api/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**delete_pix_key**](PixKeysApi.md#delete_pix_key) | **DELETE** /transactions/pix-keys/{pixKeyId} | Apagar chave Pix
[**get_pix_keys**](PixKeysApi.md#get_pix_keys) | **GET** /transactions/pix-keys | Listar chaves Pix
[**post_pix_key**](PixKeysApi.md#post_pix_key) | **POST** /transactions/pix-keys | Criar chave Pix
[**put_pix_key_default**](PixKeysApi.md#put_pix_key_default) | **PUT** /transactions/pix-keys/{pixKeyId}/default | Definir chave padrão


# **delete_pix_key**
> delete_pix_key(pix_key_id)

Apagar chave Pix

Escopo: `PIX_KEY_WRITE`.

Remove a chave da conta e do DICT. A chave padrão não pode ser apagada. Apagar de novo uma chave já apagada responde `404`.

### Example

* Basic Authentication (BasicAuth):
* Bearer Authentication (BearerAuth):

```python
import payzu_hub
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

# Configure Bearer authorization: BearerAuth
configuration = payzu_hub.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with payzu_hub.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = payzu_hub.PixKeysApi(api_client)
    pix_key_id = 'cmu5k2x0a000301s6ab12cd34' # str | Identificador da chave (`id`), não o valor dela.

    try:
        # Apagar chave Pix
        api_instance.delete_pix_key(pix_key_id)
    except Exception as e:
        print("Exception when calling PixKeysApi->delete_pix_key: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **pix_key_id** | **str**| Identificador da chave (&#x60;id&#x60;), não o valor dela. | 

### Return type

void (empty response body)

### Authorization

[BasicAuth](../README.md#BasicAuth), [BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**204** | Sem corpo. |  -  |
**400** | Requisição inválida. |  -  |
**401** | Credencial ausente, inválida ou expirada. |  -  |
**403** | Sem permissão: escopo, IP ou operação desabilitada. |  -  |
**404** | Não encontrado, ou de outra conta. |  -  |
**412** | Falta um passo antes desta operação. |  -  |
**422** | Recusa de regra de negócio. |  -  |
**500** | Erro interno do servidor. |  -  |
**502** | O banco parceiro não respondeu ou recusou. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_pix_keys**
> List[PixKey] get_pix_keys()

Listar chaves Pix

Escopo: `PIX_KEY_READ`.

Chaves da conta: a padrão primeiro e, entre as outras, da mais antiga para a mais nova.

### Example

* Basic Authentication (BasicAuth):
* Bearer Authentication (BearerAuth):

```python
import payzu_hub
from payzu_hub.models.pix_key import PixKey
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

# Configure Bearer authorization: BearerAuth
configuration = payzu_hub.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with payzu_hub.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = payzu_hub.PixKeysApi(api_client)

    try:
        # Listar chaves Pix
        api_response = api_instance.get_pix_keys()
        print("The response of PixKeysApi->get_pix_keys:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling PixKeysApi->get_pix_keys: %s\n" % e)
```



### Parameters

This endpoint does not need any parameter.

### Return type

[**List[PixKey]**](PixKey.md)

### Authorization

[BasicAuth](../README.md#BasicAuth), [BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Chaves da conta. |  -  |
**401** | Credencial ausente, inválida ou expirada. |  -  |
**403** | Sem permissão: escopo, IP ou operação desabilitada. |  -  |
**500** | Erro interno do servidor. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **post_pix_key**
> PixKey post_pix_key(create_pix_key)

Criar chave Pix

Escopo: `PIX_KEY_WRITE`.

Registra uma chave na conta, já ativa no banco parceiro. A primeira chave da conta nasce padrão. O banco parceiro cria `EVP` e `CNPJ`; a de `CPF` depende do banco parceiro da conta.

### Example

* Basic Authentication (BasicAuth):
* Bearer Authentication (BearerAuth):

```python
import payzu_hub
from payzu_hub.models.create_pix_key import CreatePixKey
from payzu_hub.models.pix_key import PixKey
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

# Configure Bearer authorization: BearerAuth
configuration = payzu_hub.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with payzu_hub.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = payzu_hub.PixKeysApi(api_client)
    create_pix_key = {"type":"EVP"} # CreatePixKey | 

    try:
        # Criar chave Pix
        api_response = api_instance.post_pix_key(create_pix_key)
        print("The response of PixKeysApi->post_pix_key:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling PixKeysApi->post_pix_key: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_pix_key** | [**CreatePixKey**](CreatePixKey.md)|  | 

### Return type

[**PixKey**](PixKey.md)

### Authorization

[BasicAuth](../README.md#BasicAuth), [BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | Chave criada. |  -  |
**400** | Requisição inválida. |  -  |
**401** | Credencial ausente, inválida ou expirada. |  -  |
**403** | Sem permissão: escopo, IP ou operação desabilitada. |  -  |
**409** | Conflito com o estado atual. |  -  |
**412** | Falta um passo antes desta operação. |  -  |
**413** | Corpo da requisição acima de 1 MiB. |  -  |
**422** | Recusa de regra de negócio. |  -  |
**500** | Erro interno do servidor. |  -  |
**502** | O banco parceiro não respondeu ou recusou. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **put_pix_key_default**
> put_pix_key_default(pix_key_id)

Definir chave padrão

Escopo: `PIX_KEY_WRITE`.

Define a chave padrão da conta, que recebe cobrança e transferência. A troca vale também no banco parceiro. Responde `204`, sem corpo.

### Example

* Basic Authentication (BasicAuth):
* Bearer Authentication (BearerAuth):

```python
import payzu_hub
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

# Configure Bearer authorization: BearerAuth
configuration = payzu_hub.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with payzu_hub.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = payzu_hub.PixKeysApi(api_client)
    pix_key_id = 'cmu5k2x0a000301s6ab12cd34' # str | Identificador da chave (`id`), não o valor dela.

    try:
        # Definir chave padrão
        api_instance.put_pix_key_default(pix_key_id)
    except Exception as e:
        print("Exception when calling PixKeysApi->put_pix_key_default: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **pix_key_id** | **str**| Identificador da chave (&#x60;id&#x60;), não o valor dela. | 

### Return type

void (empty response body)

### Authorization

[BasicAuth](../README.md#BasicAuth), [BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**204** | Sem corpo. |  -  |
**400** | Requisição inválida. |  -  |
**401** | Credencial ausente, inválida ou expirada. |  -  |
**403** | Sem permissão: escopo, IP ou operação desabilitada. |  -  |
**404** | Não encontrado, ou de outra conta. |  -  |
**412** | Falta um passo antes desta operação. |  -  |
**422** | Recusa de regra de negócio. |  -  |
**500** | Erro interno do servidor. |  -  |
**502** | O banco parceiro não respondeu ou recusou. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

