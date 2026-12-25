# payzu_hub.WebhooksApi

All URIs are relative to *https://api.hub.payzu.com.br/api/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**delete_webhook**](WebhooksApi.md#delete_webhook) | **DELETE** /transactions/webhooks/{webhookId} | Excluir endpoint de webhook
[**get_callback_secret**](WebhooksApi.md#get_callback_secret) | **GET** /transactions/callback-secret | Consultar segredo de callback
[**get_webhook_deliveries**](WebhooksApi.md#get_webhook_deliveries) | **GET** /transactions/webhooks/deliveries | Listar entregas de aviso
[**get_webhook_delivery**](WebhooksApi.md#get_webhook_delivery) | **GET** /transactions/webhooks/deliveries/{deliveryId} | Consultar entrega de aviso
[**get_webhooks**](WebhooksApi.md#get_webhooks) | **GET** /transactions/webhooks | Listar endpoints de webhook
[**post_callback_secret**](WebhooksApi.md#post_callback_secret) | **POST** /transactions/callback-secret | Emitir segredo de callback
[**post_callback_secret_rotate**](WebhooksApi.md#post_callback_secret_rotate) | **POST** /transactions/callback-secret/rotate | Rotacionar segredo de callback
[**post_webhook**](WebhooksApi.md#post_webhook) | **POST** /transactions/webhooks | Cadastrar endpoint de webhook
[**post_webhook_delivery_resend**](WebhooksApi.md#post_webhook_delivery_resend) | **POST** /transactions/webhooks/deliveries/{deliveryId}/resend | Reenviar entrega de aviso
[**post_webhook_rotate_secret**](WebhooksApi.md#post_webhook_rotate_secret) | **POST** /transactions/webhooks/{webhookId}/rotate-secret | Rotacionar segredo de webhook
[**put_webhook**](WebhooksApi.md#put_webhook) | **PUT** /transactions/webhooks/{webhookId} | Alterar endpoint de webhook


# **delete_webhook**
> delete_webhook(webhook_id)

Excluir endpoint de webhook

Escopo: `WEBHOOK_WRITE`.

Exclui o endpoint. Endpoint com entrega registrada não pode ser excluído; desative com `isActive: false`.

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
    api_instance = payzu_hub.WebhooksApi(api_client)
    webhook_id = 'cmu6w1h0k000101s6ef34gh56' # str | Identificador do endpoint.

    try:
        # Excluir endpoint de webhook
        api_instance.delete_webhook(webhook_id)
    except Exception as e:
        print("Exception when calling WebhooksApi->delete_webhook: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **webhook_id** | **str**| Identificador do endpoint. | 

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
**409** | Conflito com o estado atual. |  -  |
**422** | Recusa de regra de negócio. |  -  |
**500** | Erro interno do servidor. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_callback_secret**
> CallbackSecretStatus get_callback_secret()

Consultar segredo de callback

Escopo: `WEBHOOK_READ`.

Diz se a conta já tem segredo de callback. O valor não é devolvido.

### Example

* Basic Authentication (BasicAuth):
* Bearer Authentication (BearerAuth):

```python
import payzu_hub
from payzu_hub.models.callback_secret_status import CallbackSecretStatus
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
    api_instance = payzu_hub.WebhooksApi(api_client)

    try:
        # Consultar segredo de callback
        api_response = api_instance.get_callback_secret()
        print("The response of WebhooksApi->get_callback_secret:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling WebhooksApi->get_callback_secret: %s\n" % e)
```



### Parameters

This endpoint does not need any parameter.

### Return type

[**CallbackSecretStatus**](CallbackSecretStatus.md)

### Authorization

[BasicAuth](../README.md#BasicAuth), [BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Situação do segredo. |  -  |
**401** | Credencial ausente, inválida ou expirada. |  -  |
**403** | Sem permissão: escopo, IP ou operação desabilitada. |  -  |
**500** | Erro interno do servidor. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_webhook_deliveries**
> WebhookDeliveryList get_webhook_deliveries(limit=limit, cursor=cursor, webhook_id=webhook_id, status=status, event=event)

Listar entregas de aviso

Escopo: `WEBHOOK_READ`.

Entregas dos avisos da conta, aos webhooks cadastrados e às `callbackUrl` das operações, da mais recente para a mais antiga, paginadas por cursor. Sem o corpo enviado nem a resposta do endpoint, que estão na consulta da entrega.

### Example

* Basic Authentication (BasicAuth):
* Bearer Authentication (BearerAuth):

```python
import payzu_hub
from payzu_hub.models.webhook_delivery_list import WebhookDeliveryList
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
    api_instance = payzu_hub.WebhooksApi(api_client)
    limit = 56 # int | Itens por página, de 1 a 100. (optional)
    cursor = 'cursor_example' # str | `nextCursor` da página anterior. (optional)
    webhook_id = 'webhook_id_example' # str | Só as entregas de um webhook cadastrado. (optional)
    status = 'status_example' # str | Estado da entrega. (optional)
    event = 'event_example' # str | Evento avisado. (optional)

    try:
        # Listar entregas de aviso
        api_response = api_instance.get_webhook_deliveries(limit=limit, cursor=cursor, webhook_id=webhook_id, status=status, event=event)
        print("The response of WebhooksApi->get_webhook_deliveries:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling WebhooksApi->get_webhook_deliveries: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **limit** | **int**| Itens por página, de 1 a 100. | [optional] 
 **cursor** | **str**| &#x60;nextCursor&#x60; da página anterior. | [optional] 
 **webhook_id** | **str**| Só as entregas de um webhook cadastrado. | [optional] 
 **status** | **str**| Estado da entrega. | [optional] 
 **event** | **str**| Evento avisado. | [optional] 

### Return type

[**WebhookDeliveryList**](WebhookDeliveryList.md)

### Authorization

[BasicAuth](../README.md#BasicAuth), [BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Página de entregas. |  -  |
**400** | Requisição inválida. |  -  |
**401** | Credencial ausente, inválida ou expirada. |  -  |
**403** | Sem permissão: escopo, IP ou operação desabilitada. |  -  |
**500** | Erro interno do servidor. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_webhook_delivery**
> WebhookDeliveryDetail get_webhook_delivery(delivery_id)

Consultar entrega de aviso

Escopo: `WEBHOOK_READ`.

Uma entrega, com o corpo enviado e o trecho da resposta do seu endpoint. Entrega de outra conta responde o mesmo `404` de uma inexistente.

### Example

* Basic Authentication (BasicAuth):
* Bearer Authentication (BearerAuth):

```python
import payzu_hub
from payzu_hub.models.webhook_delivery_detail import WebhookDeliveryDetail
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
    api_instance = payzu_hub.WebhooksApi(api_client)
    delivery_id = 'cmu1r7x2k000701s6dlvr0007' # str | Identificador da entrega, o `X-Payzu-Delivery` do aviso.

    try:
        # Consultar entrega de aviso
        api_response = api_instance.get_webhook_delivery(delivery_id)
        print("The response of WebhooksApi->get_webhook_delivery:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling WebhooksApi->get_webhook_delivery: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **delivery_id** | **str**| Identificador da entrega, o &#x60;X-Payzu-Delivery&#x60; do aviso. | 

### Return type

[**WebhookDeliveryDetail**](WebhookDeliveryDetail.md)

### Authorization

[BasicAuth](../README.md#BasicAuth), [BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Entrega. |  -  |
**400** | Requisição inválida. |  -  |
**401** | Credencial ausente, inválida ou expirada. |  -  |
**403** | Sem permissão: escopo, IP ou operação desabilitada. |  -  |
**404** | Não encontrado, ou de outra conta. |  -  |
**500** | Erro interno do servidor. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_webhooks**
> List[Webhook] get_webhooks()

Listar endpoints de webhook

Escopo: `WEBHOOK_READ`.

Endpoints cadastrados na conta, do mais antigo para o mais novo. O segredo não é devolvido.

### Example

* Basic Authentication (BasicAuth):
* Bearer Authentication (BearerAuth):

```python
import payzu_hub
from payzu_hub.models.webhook import Webhook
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
    api_instance = payzu_hub.WebhooksApi(api_client)

    try:
        # Listar endpoints de webhook
        api_response = api_instance.get_webhooks()
        print("The response of WebhooksApi->get_webhooks:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling WebhooksApi->get_webhooks: %s\n" % e)
```



### Parameters

This endpoint does not need any parameter.

### Return type

[**List[Webhook]**](Webhook.md)

### Authorization

[BasicAuth](../README.md#BasicAuth), [BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Endpoints. |  -  |
**401** | Credencial ausente, inválida ou expirada. |  -  |
**403** | Sem permissão: escopo, IP ou operação desabilitada. |  -  |
**500** | Erro interno do servidor. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **post_callback_secret**
> CallbackSecret post_callback_secret()

Emitir segredo de callback

Escopo: `WEBHOOK_WRITE`.

Emite o segredo da conta que assina os avisos enviados à `callbackUrl` das operações. Sem ele, operação com `callbackUrl` é recusada. Já existindo segredo, responde `409`.

### Example

* Basic Authentication (BasicAuth):
* Bearer Authentication (BearerAuth):

```python
import payzu_hub
from payzu_hub.models.callback_secret import CallbackSecret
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
    api_instance = payzu_hub.WebhooksApi(api_client)

    try:
        # Emitir segredo de callback
        api_response = api_instance.post_callback_secret()
        print("The response of WebhooksApi->post_callback_secret:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling WebhooksApi->post_callback_secret: %s\n" % e)
```



### Parameters

This endpoint does not need any parameter.

### Return type

[**CallbackSecret**](CallbackSecret.md)

### Authorization

[BasicAuth](../README.md#BasicAuth), [BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | Segredo emitido. Só aparece nesta resposta. |  -  |
**401** | Credencial ausente, inválida ou expirada. |  -  |
**403** | Sem permissão: escopo, IP ou operação desabilitada. |  -  |
**409** | Conflito com o estado atual. |  -  |
**412** | Falta um passo antes desta operação. |  -  |
**500** | Erro interno do servidor. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **post_callback_secret_rotate**
> CallbackSecret post_callback_secret_rotate()

Rotacionar segredo de callback

Escopo: `WEBHOOK_WRITE`.

Gera um segredo de callback novo. O anterior para de valer na hora.

### Example

* Basic Authentication (BasicAuth):
* Bearer Authentication (BearerAuth):

```python
import payzu_hub
from payzu_hub.models.callback_secret import CallbackSecret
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
    api_instance = payzu_hub.WebhooksApi(api_client)

    try:
        # Rotacionar segredo de callback
        api_response = api_instance.post_callback_secret_rotate()
        print("The response of WebhooksApi->post_callback_secret_rotate:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling WebhooksApi->post_callback_secret_rotate: %s\n" % e)
```



### Parameters

This endpoint does not need any parameter.

### Return type

[**CallbackSecret**](CallbackSecret.md)

### Authorization

[BasicAuth](../README.md#BasicAuth), [BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Segredo novo. Só aparece nesta resposta. |  -  |
**401** | Credencial ausente, inválida ou expirada. |  -  |
**403** | Sem permissão: escopo, IP ou operação desabilitada. |  -  |
**412** | Falta um passo antes desta operação. |  -  |
**500** | Erro interno do servidor. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **post_webhook**
> WebhookCreated post_webhook(create_webhook)

Cadastrar endpoint de webhook

Escopo: `WEBHOOK_WRITE`.

Cadastra um endpoint e devolve o segredo que assina os avisos. O segredo só aparece nesta resposta.

### Example

* Basic Authentication (BasicAuth):
* Bearer Authentication (BearerAuth):

```python
import payzu_hub
from payzu_hub.models.create_webhook import CreateWebhook
from payzu_hub.models.webhook_created import WebhookCreated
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
    api_instance = payzu_hub.WebhooksApi(api_client)
    create_webhook = {"url":"https://sualoja.com.br/webhooks/payzu","events":["PAYMENT_PAID","PAYMENT_EXPIRED","WITHDRAW_COMPLETED","WITHDRAW_FAILED"]} # CreateWebhook | 

    try:
        # Cadastrar endpoint de webhook
        api_response = api_instance.post_webhook(create_webhook)
        print("The response of WebhooksApi->post_webhook:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling WebhooksApi->post_webhook: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_webhook** | [**CreateWebhook**](CreateWebhook.md)|  | 

### Return type

[**WebhookCreated**](WebhookCreated.md)

### Authorization

[BasicAuth](../README.md#BasicAuth), [BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | Endpoint cadastrado. |  -  |
**400** | Requisição inválida. |  -  |
**401** | Credencial ausente, inválida ou expirada. |  -  |
**403** | Sem permissão: escopo, IP ou operação desabilitada. |  -  |
**409** | Conflito com o estado atual. |  -  |
**412** | Falta um passo antes desta operação. |  -  |
**413** | Corpo da requisição acima de 1 MiB. |  -  |
**422** | Recusa de regra de negócio. |  -  |
**500** | Erro interno do servidor. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **post_webhook_delivery_resend**
> WebhookDeliveryDetail post_webhook_delivery_resend(delivery_id)

Reenviar entrega de aviso

Escopo: `WEBHOOK_WRITE`.

Manda de novo o mesmo corpo, com o mesmo `X-Payzu-Delivery`, assinado com o segredo atual, e devolve a entrega já com o resultado desta tentativa. Uma entrega `DELIVERED` continua `DELIVERED` mesmo se o reenvio falhar. Cota: 20 reenvios por minuto por conta.

### Example

* Basic Authentication (BasicAuth):
* Bearer Authentication (BearerAuth):

```python
import payzu_hub
from payzu_hub.models.webhook_delivery_detail import WebhookDeliveryDetail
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
    api_instance = payzu_hub.WebhooksApi(api_client)
    delivery_id = 'cmu1r7x2k000701s6dlvr0007' # str | Identificador da entrega, o `X-Payzu-Delivery` do aviso.

    try:
        # Reenviar entrega de aviso
        api_response = api_instance.post_webhook_delivery_resend(delivery_id)
        print("The response of WebhooksApi->post_webhook_delivery_resend:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling WebhooksApi->post_webhook_delivery_resend: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **delivery_id** | **str**| Identificador da entrega, o &#x60;X-Payzu-Delivery&#x60; do aviso. | 

### Return type

[**WebhookDeliveryDetail**](WebhookDeliveryDetail.md)

### Authorization

[BasicAuth](../README.md#BasicAuth), [BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | A entrega relida, com o resultado do reenvio. |  -  |
**400** | Requisição inválida. |  -  |
**401** | Credencial ausente, inválida ou expirada. |  -  |
**403** | Sem permissão: escopo, IP ou operação desabilitada. |  -  |
**404** | Não encontrado, ou de outra conta. |  -  |
**422** | Recusa de regra de negócio. |  -  |
**429** | Cota de requisições excedida. |  * Retry-After - Segundos até poder repetir. <br>  |
**500** | Erro interno do servidor. |  -  |
**503** | Serviço de consulta ou limitador indisponível; nada foi feito. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **post_webhook_rotate_secret**
> WebhookSecretRotated post_webhook_rotate_secret(webhook_id)

Rotacionar segredo de webhook

Escopo: `WEBHOOK_WRITE`.

Gera um segredo novo para o endpoint e o devolve só nesta resposta. O segredo anterior segue assinando os avisos por 24 horas, em `X-Payzu-Signature-Previous`. Rotacionar de novo nesse prazo, ou trocar a URL do endpoint, encerra na hora a validade do anterior.

### Example

* Basic Authentication (BasicAuth):
* Bearer Authentication (BearerAuth):

```python
import payzu_hub
from payzu_hub.models.webhook_secret_rotated import WebhookSecretRotated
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
    api_instance = payzu_hub.WebhooksApi(api_client)
    webhook_id = 'cmu6w1h0k000101s6ef34gh56' # str | Identificador do endpoint.

    try:
        # Rotacionar segredo de webhook
        api_response = api_instance.post_webhook_rotate_secret(webhook_id)
        print("The response of WebhooksApi->post_webhook_rotate_secret:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling WebhooksApi->post_webhook_rotate_secret: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **webhook_id** | **str**| Identificador do endpoint. | 

### Return type

[**WebhookSecretRotated**](WebhookSecretRotated.md)

### Authorization

[BasicAuth](../README.md#BasicAuth), [BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Endpoint com o segredo novo. O segredo só aparece nesta resposta. |  -  |
**400** | Requisição inválida. |  -  |
**401** | Credencial ausente, inválida ou expirada. |  -  |
**403** | Sem permissão: escopo, IP ou operação desabilitada. |  -  |
**404** | Não encontrado, ou de outra conta. |  -  |
**412** | Falta um passo antes desta operação. |  -  |
**413** | Corpo da requisição acima de 1 MiB. |  -  |
**422** | Recusa de regra de negócio. |  -  |
**500** | Erro interno do servidor. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **put_webhook**
> Webhook put_webhook(webhook_id, update_webhook)

Alterar endpoint de webhook

Escopo: `WEBHOOK_WRITE`.

Altera a URL, os eventos ou o estado do endpoint. Envie ao menos um campo. `isActive: false` para os avisos ao endpoint na hora.

### Example

* Basic Authentication (BasicAuth):
* Bearer Authentication (BearerAuth):

```python
import payzu_hub
from payzu_hub.models.update_webhook import UpdateWebhook
from payzu_hub.models.webhook import Webhook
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
    api_instance = payzu_hub.WebhooksApi(api_client)
    webhook_id = 'cmu6w1h0k000101s6ef34gh56' # str | Identificador do endpoint.
    update_webhook = {"isActive":false} # UpdateWebhook | 

    try:
        # Alterar endpoint de webhook
        api_response = api_instance.put_webhook(webhook_id, update_webhook)
        print("The response of WebhooksApi->put_webhook:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling WebhooksApi->put_webhook: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **webhook_id** | **str**| Identificador do endpoint. | 
 **update_webhook** | [**UpdateWebhook**](UpdateWebhook.md)|  | 

### Return type

[**Webhook**](Webhook.md)

### Authorization

[BasicAuth](../README.md#BasicAuth), [BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Endpoint alterado. |  -  |
**400** | Requisição inválida. |  -  |
**401** | Credencial ausente, inválida ou expirada. |  -  |
**403** | Sem permissão: escopo, IP ou operação desabilitada. |  -  |
**404** | Não encontrado, ou de outra conta. |  -  |
**409** | Conflito com o estado atual. |  -  |
**412** | Falta um passo antes desta operação. |  -  |
**413** | Corpo da requisição acima de 1 MiB. |  -  |
**422** | Recusa de regra de negócio. |  -  |
**500** | Erro interno do servidor. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

