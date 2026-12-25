# payzu_hub.InternalTransfersApi

All URIs are relative to *https://api.hub.payzu.com.br/api/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**get_internal_transfer**](InternalTransfersApi.md#get_internal_transfer) | **GET** /transactions/internal-transfer/{transferId} | Consultar transferência
[**get_internal_transfer_receipt**](InternalTransfersApi.md#get_internal_transfer_receipt) | **GET** /transactions/internal-transfer/{transferId}/receipt | Comprovante da transferência
[**get_internal_transfers**](InternalTransfersApi.md#get_internal_transfers) | **GET** /transactions/internal-transfer | Listar transferências
[**post_internal_transfer**](InternalTransfersApi.md#post_internal_transfer) | **POST** /transactions/internal-transfer | Transferir para outra conta PayZu


# **get_internal_transfer**
> InternalTransfer get_internal_transfer(transfer_id)

Consultar transferência

Escopo: `INTERNAL_TRANSFER_READ`.

Transferência enviada ou recebida. Aceita o `id` da transferência e o `transferId` dos webhooks. A recebida que não está `CONFIRMED` responde `404`.

### Example

* Basic Authentication (BasicAuth):
* Bearer Authentication (BearerAuth):

```python
import payzu_hub
from payzu_hub.models.internal_transfer import InternalTransfer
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
    api_instance = payzu_hub.InternalTransfersApi(api_client)
    transfer_id = 'P20261005120244L9G3VH6KMAC127431' # str | Identificador da transferência.

    try:
        # Consultar transferência
        api_response = api_instance.get_internal_transfer(transfer_id)
        print("The response of InternalTransfersApi->get_internal_transfer:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling InternalTransfersApi->get_internal_transfer: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **transfer_id** | **str**| Identificador da transferência. | 

### Return type

[**InternalTransfer**](InternalTransfer.md)

### Authorization

[BasicAuth](../README.md#BasicAuth), [BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Transferência. |  -  |
**400** | Requisição inválida. |  -  |
**401** | Credencial ausente, inválida ou expirada. |  -  |
**403** | Sem permissão: escopo, IP ou operação desabilitada. |  -  |
**404** | Não encontrado, ou de outra conta. |  -  |
**500** | Erro interno do servidor. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_internal_transfer_receipt**
> Receipt get_internal_transfer_receipt(transfer_id)

Comprovante da transferência

Escopo: `INTERNAL_TRANSFER_READ`.

PDF do comprovante, em base64. Só para transferência `CONFIRMED`. Não é comprovante de Pix e não tem end-to-end. Para quem recebeu, a que não está `CONFIRMED` responde `404`.

### Example

* Basic Authentication (BasicAuth):
* Bearer Authentication (BearerAuth):

```python
import payzu_hub
from payzu_hub.models.receipt import Receipt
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
    api_instance = payzu_hub.InternalTransfersApi(api_client)
    transfer_id = 'P20261005120244L9G3VH6KMAC127431' # str | Identificador da transferência.

    try:
        # Comprovante da transferência
        api_response = api_instance.get_internal_transfer_receipt(transfer_id)
        print("The response of InternalTransfersApi->get_internal_transfer_receipt:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling InternalTransfersApi->get_internal_transfer_receipt: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **transfer_id** | **str**| Identificador da transferência. | 

### Return type

[**Receipt**](Receipt.md)

### Authorization

[BasicAuth](../README.md#BasicAuth), [BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Comprovante. |  -  |
**400** | Requisição inválida. |  -  |
**401** | Credencial ausente, inválida ou expirada. |  -  |
**403** | Sem permissão: escopo, IP ou operação desabilitada. |  -  |
**404** | Não encontrado, ou de outra conta. |  -  |
**422** | Recusa de regra de negócio. |  -  |
**500** | Erro interno do servidor. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_internal_transfers**
> InternalTransferList get_internal_transfers(limit=limit, cursor=cursor, status=status, side=side, date_from=date_from, date_to=date_to, end_to_end_id=end_to_end_id, sort_direction=sort_direction, date_field=date_field)

Listar transferências

Escopo: `INTERNAL_TRANSFER_READ`.

Transferências enviadas e recebidas pela conta, da mais recente para a mais antiga, paginadas por cursor. As recebidas só aparecem quando `CONFIRMED`, com qualquer filtro.

### Example

* Basic Authentication (BasicAuth):
* Bearer Authentication (BearerAuth):

```python
import payzu_hub
from payzu_hub.models.internal_transfer_list import InternalTransferList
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
    api_instance = payzu_hub.InternalTransfersApi(api_client)
    limit = 56 # int | Itens por página, de 1 a 100. (optional)
    cursor = 'cursor_example' # str | `nextCursor` da página anterior. (optional)
    status = 'status_example' # str | Estado da transferência. (optional)
    side = 'side_example' # str | Só um lado: `SENT` ou `RECEIVED`. Sem ele, vêm os dois. (optional)
    date_from = 'date_from_example' # str | Início do período, sobre a data de criação. ISO 8601 ou `AAAA-MM-DD`; data sem hora, ou instante exatamente à meia-noite UTC, vale o dia inteiro no horário de Brasília. (optional)
    date_to = 'date_to_example' # str | Fim do período, sobre a data de criação. ISO 8601 ou `AAAA-MM-DD`; data sem hora, ou instante exatamente à meia-noite UTC, vale o dia inteiro no horário de Brasília. (optional)
    end_to_end_id = 'end_to_end_id_example' # str | Identificador end-to-end do Pix, exato. (optional)
    sort_direction = 'sort_direction_example' # str | O sentido da ordem pela data da lista: `desc` (padrão) do mais recente para o mais antigo, `asc` do mais antigo para o mais recente. O desempate é pelo identificador, no mesmo sentido. (optional)
    date_field = 'date_field_example' # str | A data que o período (`dateFrom`/`dateTo`) e a ordem usam: `createdAt` (padrão), o pedido; ou `confirmedAt`, a confirmação. Com `confirmedAt` só vêm transferências confirmadas, mesmo sem período: a que não confirmou não tem a data. (optional)

    try:
        # Listar transferências
        api_response = api_instance.get_internal_transfers(limit=limit, cursor=cursor, status=status, side=side, date_from=date_from, date_to=date_to, end_to_end_id=end_to_end_id, sort_direction=sort_direction, date_field=date_field)
        print("The response of InternalTransfersApi->get_internal_transfers:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling InternalTransfersApi->get_internal_transfers: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **limit** | **int**| Itens por página, de 1 a 100. | [optional] 
 **cursor** | **str**| &#x60;nextCursor&#x60; da página anterior. | [optional] 
 **status** | **str**| Estado da transferência. | [optional] 
 **side** | **str**| Só um lado: &#x60;SENT&#x60; ou &#x60;RECEIVED&#x60;. Sem ele, vêm os dois. | [optional] 
 **date_from** | **str**| Início do período, sobre a data de criação. ISO 8601 ou &#x60;AAAA-MM-DD&#x60;; data sem hora, ou instante exatamente à meia-noite UTC, vale o dia inteiro no horário de Brasília. | [optional] 
 **date_to** | **str**| Fim do período, sobre a data de criação. ISO 8601 ou &#x60;AAAA-MM-DD&#x60;; data sem hora, ou instante exatamente à meia-noite UTC, vale o dia inteiro no horário de Brasília. | [optional] 
 **end_to_end_id** | **str**| Identificador end-to-end do Pix, exato. | [optional] 
 **sort_direction** | **str**| O sentido da ordem pela data da lista: &#x60;desc&#x60; (padrão) do mais recente para o mais antigo, &#x60;asc&#x60; do mais antigo para o mais recente. O desempate é pelo identificador, no mesmo sentido. | [optional] 
 **date_field** | **str**| A data que o período (&#x60;dateFrom&#x60;/&#x60;dateTo&#x60;) e a ordem usam: &#x60;createdAt&#x60; (padrão), o pedido; ou &#x60;confirmedAt&#x60;, a confirmação. Com &#x60;confirmedAt&#x60; só vêm transferências confirmadas, mesmo sem período: a que não confirmou não tem a data. | [optional] 

### Return type

[**InternalTransferList**](InternalTransferList.md)

### Authorization

[BasicAuth](../README.md#BasicAuth), [BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Página de transferências. |  -  |
**400** | Requisição inválida. |  -  |
**401** | Credencial ausente, inválida ou expirada. |  -  |
**403** | Sem permissão: escopo, IP ou operação desabilitada. |  -  |
**500** | Erro interno do servidor. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **post_internal_transfer**
> InternalTransfer post_internal_transfer(create_internal_transfer, idempotency_key=idempotency_key)

Transferir para outra conta PayZu

Escopo: `INTERNAL_TRANSFER`.

Move saldo para outra conta PayZu, informada pela agência e pelo número, sem passar pelo Pix. É síncrona: `CONFIRMED` na resposta é dinheiro entregue. A tarifa é somada por cima. Num `502` sem resposta do banco parceiro, ou com recusa temporária, a transferência fica `REQUESTED` e só a mesma `Idempotency-Key` devolve a original; recusa definitiva deixa a transferência `FAILED`. Cota: 5 por minuto por credencial e 10 por conta.

### Example

* Basic Authentication (BasicAuth):
* Bearer Authentication (BearerAuth):

```python
import payzu_hub
from payzu_hub.models.create_internal_transfer import CreateInternalTransfer
from payzu_hub.models.internal_transfer import InternalTransfer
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
    api_instance = payzu_hub.InternalTransfersApi(api_client)
    create_internal_transfer = {"amount":10000,"destinationAccount":{"branch":"0001","number":"998812"},"comment":"Repasse do mês","externalRef":"repasse-outubro"} # CreateInternalTransfer | 
    idempotency_key = 'a4b8c2d6-1e3f-4a5b-9c7d-6e8f0a1b2c3d' # str | Valor único por operação, de 1 a 255 caracteres ASCII visíveis, sem espaço. Repetir a chave com o mesmo valor e destino retorna a operação original; com outro valor ou destino, `409`. `comment`, `callbackUrl`, `externalRef` e `metadata` ficam fora da comparação. Vale por conta, sem expiração. Sem a chave, o pedido ainda é aceito, e a resposta traz `Deprecation` e `Sunset`; a partir de 1º de fevereiro de 2027, sem ela a resposta é `400 TRANSFER_MISSING_IDEMPOTENCY_KEY`. Se a operação da chave foi recusada, a repetição responde `409 TRANSFER_ALREADY_REFUSED`, e tentar de novo pede outra chave. (optional)

    try:
        # Transferir para outra conta PayZu
        api_response = api_instance.post_internal_transfer(create_internal_transfer, idempotency_key=idempotency_key)
        print("The response of InternalTransfersApi->post_internal_transfer:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling InternalTransfersApi->post_internal_transfer: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_internal_transfer** | [**CreateInternalTransfer**](CreateInternalTransfer.md)|  | 
 **idempotency_key** | **str**| Valor único por operação, de 1 a 255 caracteres ASCII visíveis, sem espaço. Repetir a chave com o mesmo valor e destino retorna a operação original; com outro valor ou destino, &#x60;409&#x60;. &#x60;comment&#x60;, &#x60;callbackUrl&#x60;, &#x60;externalRef&#x60; e &#x60;metadata&#x60; ficam fora da comparação. Vale por conta, sem expiração. Sem a chave, o pedido ainda é aceito, e a resposta traz &#x60;Deprecation&#x60; e &#x60;Sunset&#x60;; a partir de 1º de fevereiro de 2027, sem ela a resposta é &#x60;400 TRANSFER_MISSING_IDEMPOTENCY_KEY&#x60;. Se a operação da chave foi recusada, a repetição responde &#x60;409 TRANSFER_ALREADY_REFUSED&#x60;, e tentar de novo pede outra chave. | [optional] 

### Return type

[**InternalTransfer**](InternalTransfer.md)

### Authorization

[BasicAuth](../README.md#BasicAuth), [BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | Transferência registrada. |  * Idempotent-Replayed - &#x60;true&#x60; quando a resposta é a repetição de uma operação que a mesma &#x60;Idempotency-Key&#x60; já tinha criado; o status não muda. Ausente quando a operação nasceu agora. <br>  * Deprecation - Só quando o pedido veio sem &#x60;Idempotency-Key&#x60; (RFC 9745): pedir sem a chave está descontinuado. Valor fixo, &#x60;@1796094000&#x60;. <br>  * Sunset - Só quando o pedido veio sem &#x60;Idempotency-Key&#x60; (RFC 8594): a partir desta data, o pedido sem a chave é &#x60;400&#x60;. Valor fixo, &#x60;Mon, 01 Feb 2027 03:00:00 GMT&#x60;. <br>  |
**400** | Requisição inválida. |  -  |
**401** | Credencial ausente, inválida ou expirada. |  -  |
**403** | Sem permissão: escopo, IP ou operação desabilitada. |  -  |
**404** | Não encontrado, ou de outra conta. |  -  |
**409** | Conflito com o estado atual. |  -  |
**412** | Falta um passo antes desta operação. |  -  |
**413** | Corpo da requisição acima de 1 MiB. |  -  |
**422** | Recusa de regra de negócio. |  -  |
**429** | Cota de requisições excedida. |  * Retry-After - Segundos até poder repetir. <br>  |
**500** | Erro interno do servidor. |  -  |
**502** | O banco parceiro não respondeu ou recusou. |  -  |
**503** | Serviço de consulta ou limitador indisponível; nada foi feito. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

