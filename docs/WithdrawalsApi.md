# payzu_hub.WithdrawalsApi

All URIs are relative to *https://api.hub.payzu.com.br/api/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**get_withdraw**](WithdrawalsApi.md#get_withdraw) | **GET** /transactions/withdraw/{withdrawId} | Consultar saque
[**get_withdraw_receipt**](WithdrawalsApi.md#get_withdraw_receipt) | **GET** /transactions/withdraw/{withdrawId}/receipt | Comprovante do saque
[**get_withdraws**](WithdrawalsApi.md#get_withdraws) | **GET** /transactions/withdraw | Listar saques
[**post_withdraw**](WithdrawalsApi.md#post_withdraw) | **POST** /transactions/withdraw | Sacar para chave Pix


# **get_withdraw**
> WithdrawDetail get_withdraw(withdraw_id)

Consultar saque

Escopo: `WITHDRAW_READ`.

Saque ou pagamento de QR Code, com o ciclo completo. Aceita o `id` do saque e o `withdrawId` dos webhooks.

### Example

* Basic Authentication (BasicAuth):
* Bearer Authentication (BearerAuth):

```python
import payzu_hub
from payzu_hub.models.withdraw_detail import WithdrawDetail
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
    api_instance = payzu_hub.WithdrawalsApi(api_client)
    withdraw_id = 'P20261005114011R4D8TN2WQZC127431' # str | Identificador do saque ou do pagamento de QR Code.

    try:
        # Consultar saque
        api_response = api_instance.get_withdraw(withdraw_id)
        print("The response of WithdrawalsApi->get_withdraw:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling WithdrawalsApi->get_withdraw: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **withdraw_id** | **str**| Identificador do saque ou do pagamento de QR Code. | 

### Return type

[**WithdrawDetail**](WithdrawDetail.md)

### Authorization

[BasicAuth](../README.md#BasicAuth), [BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Saque. |  -  |
**400** | Requisição inválida. |  -  |
**401** | Credencial ausente, inválida ou expirada. |  -  |
**403** | Sem permissão: escopo, IP ou operação desabilitada. |  -  |
**404** | Não encontrado, ou de outra conta. |  -  |
**500** | Erro interno do servidor. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_withdraw_receipt**
> Receipt get_withdraw_receipt(withdraw_id)

Comprovante do saque

Escopo: `WITHDRAW_READ`.

PDF do comprovante, em base64. Só para saque `CONFIRMED`.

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
    api_instance = payzu_hub.WithdrawalsApi(api_client)
    withdraw_id = 'P20261005114011R4D8TN2WQZC127431' # str | Identificador do saque ou do pagamento de QR Code.

    try:
        # Comprovante do saque
        api_response = api_instance.get_withdraw_receipt(withdraw_id)
        print("The response of WithdrawalsApi->get_withdraw_receipt:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling WithdrawalsApi->get_withdraw_receipt: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **withdraw_id** | **str**| Identificador do saque ou do pagamento de QR Code. | 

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

# **get_withdraws**
> WithdrawList get_withdraws(limit=limit, cursor=cursor, status=status, date_from=date_from, date_to=date_to, end_to_end_id=end_to_end_id, date_field=date_field, sort_direction=sort_direction)

Listar saques

Escopo: `WITHDRAW_READ`.

Saques e pagamentos de QR Code da conta, do mais recente para o mais antigo, paginados por cursor. A chave de destino vem mascarada.

### Example

* Basic Authentication (BasicAuth):
* Bearer Authentication (BearerAuth):

```python
import payzu_hub
from payzu_hub.models.withdraw_list import WithdrawList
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
    api_instance = payzu_hub.WithdrawalsApi(api_client)
    limit = 56 # int | Itens por página, de 1 a 100. (optional)
    cursor = 'cursor_example' # str | `nextCursor` da página anterior. (optional)
    status = 'status_example' # str | Estado da operação: `PROCESSING`, `CONFIRMED` ou `FAILED`. (optional)
    date_from = 'date_from_example' # str | Início do período, sobre a data de criação. ISO 8601 ou `AAAA-MM-DD`; data sem hora, ou instante exatamente à meia-noite UTC, vale o dia inteiro no horário de Brasília. (optional)
    date_to = 'date_to_example' # str | Fim do período, sobre a data de criação. ISO 8601 ou `AAAA-MM-DD`; data sem hora, ou instante exatamente à meia-noite UTC, vale o dia inteiro no horário de Brasília. (optional)
    end_to_end_id = 'end_to_end_id_example' # str | Identificador end-to-end do Pix, exato. (optional)
    date_field = 'date_field_example' # str | A data que o período (`dateFrom`/`dateTo`) e a ordem usam: `createdAt` (padrão), o pedido; ou `confirmedAt`, a chegada do dinheiro ao destino. Com `confirmedAt` só vêm saques confirmados, mesmo sem período: o que falhou ou ainda está a caminho não tem a data. (optional)
    sort_direction = 'sort_direction_example' # str | O sentido da ordem pela data da lista: `desc` (padrão) do mais recente para o mais antigo, `asc` do mais antigo para o mais recente. O desempate é pelo identificador, no mesmo sentido. (optional)

    try:
        # Listar saques
        api_response = api_instance.get_withdraws(limit=limit, cursor=cursor, status=status, date_from=date_from, date_to=date_to, end_to_end_id=end_to_end_id, date_field=date_field, sort_direction=sort_direction)
        print("The response of WithdrawalsApi->get_withdraws:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling WithdrawalsApi->get_withdraws: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **limit** | **int**| Itens por página, de 1 a 100. | [optional] 
 **cursor** | **str**| &#x60;nextCursor&#x60; da página anterior. | [optional] 
 **status** | **str**| Estado da operação: &#x60;PROCESSING&#x60;, &#x60;CONFIRMED&#x60; ou &#x60;FAILED&#x60;. | [optional] 
 **date_from** | **str**| Início do período, sobre a data de criação. ISO 8601 ou &#x60;AAAA-MM-DD&#x60;; data sem hora, ou instante exatamente à meia-noite UTC, vale o dia inteiro no horário de Brasília. | [optional] 
 **date_to** | **str**| Fim do período, sobre a data de criação. ISO 8601 ou &#x60;AAAA-MM-DD&#x60;; data sem hora, ou instante exatamente à meia-noite UTC, vale o dia inteiro no horário de Brasília. | [optional] 
 **end_to_end_id** | **str**| Identificador end-to-end do Pix, exato. | [optional] 
 **date_field** | **str**| A data que o período (&#x60;dateFrom&#x60;/&#x60;dateTo&#x60;) e a ordem usam: &#x60;createdAt&#x60; (padrão), o pedido; ou &#x60;confirmedAt&#x60;, a chegada do dinheiro ao destino. Com &#x60;confirmedAt&#x60; só vêm saques confirmados, mesmo sem período: o que falhou ou ainda está a caminho não tem a data. | [optional] 
 **sort_direction** | **str**| O sentido da ordem pela data da lista: &#x60;desc&#x60; (padrão) do mais recente para o mais antigo, &#x60;asc&#x60; do mais antigo para o mais recente. O desempate é pelo identificador, no mesmo sentido. | [optional] 

### Return type

[**WithdrawList**](WithdrawList.md)

### Authorization

[BasicAuth](../README.md#BasicAuth), [BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Página de saques. |  -  |
**400** | Requisição inválida. |  -  |
**401** | Credencial ausente, inválida ou expirada. |  -  |
**403** | Sem permissão: escopo, IP ou operação desabilitada. |  -  |
**500** | Erro interno do servidor. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **post_withdraw**
> Withdraw post_withdraw(create_withdraw, idempotency_key=idempotency_key)

Sacar para chave Pix

Escopo: `WITHDRAW`.

Envia dinheiro da conta para uma chave Pix. `amount` é o que chega; a tarifa é somada por cima e debitada junto. A resposta `201` não é dinheiro entregue: a confirmação vem pelo webhook `WITHDRAW_COMPLETED` e a falha por `WITHDRAW_FAILED`. Cota: 5 por minuto por credencial e 10 por conta, somados com pagamento de QR Code e estorno.

### Example

* Basic Authentication (BasicAuth):
* Bearer Authentication (BearerAuth):

```python
import payzu_hub
from payzu_hub.models.create_withdraw import CreateWithdraw
from payzu_hub.models.withdraw import Withdraw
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
    api_instance = payzu_hub.WithdrawalsApi(api_client)
    create_withdraw = {"amount":10000,"pixKey":"fulano@exemplo.com","pixKeyType":"EMAIL","comment":"Repasse semanal","externalRef":"repasse-0917","metadata":{"fornecedor":"F-88"}} # CreateWithdraw | 
    idempotency_key = '3d6f0a2b-9c1e-4f7a-8b5d-2e4c6a8f0b1d' # str | Valor único por operação, de 1 a 255 caracteres ASCII visíveis, sem espaço. Repetir a chave com o mesmo valor e destino retorna a operação original; com outro valor ou destino, `409`. `comment`, `callbackUrl`, `externalRef` e `metadata` ficam fora da comparação. Vale por conta, sem expiração. Sem a chave, o pedido ainda é aceito, e a resposta traz `Deprecation` e `Sunset`; a partir de 1º de fevereiro de 2027, sem ela a resposta é `400 WITHDRAW_MISSING_IDEMPOTENCY_KEY`. Se a operação da chave foi recusada, a repetição responde `409 WITHDRAW_ALREADY_REFUSED`, e tentar de novo pede outra chave. (optional)

    try:
        # Sacar para chave Pix
        api_response = api_instance.post_withdraw(create_withdraw, idempotency_key=idempotency_key)
        print("The response of WithdrawalsApi->post_withdraw:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling WithdrawalsApi->post_withdraw: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_withdraw** | [**CreateWithdraw**](CreateWithdraw.md)|  | 
 **idempotency_key** | **str**| Valor único por operação, de 1 a 255 caracteres ASCII visíveis, sem espaço. Repetir a chave com o mesmo valor e destino retorna a operação original; com outro valor ou destino, &#x60;409&#x60;. &#x60;comment&#x60;, &#x60;callbackUrl&#x60;, &#x60;externalRef&#x60; e &#x60;metadata&#x60; ficam fora da comparação. Vale por conta, sem expiração. Sem a chave, o pedido ainda é aceito, e a resposta traz &#x60;Deprecation&#x60; e &#x60;Sunset&#x60;; a partir de 1º de fevereiro de 2027, sem ela a resposta é &#x60;400 WITHDRAW_MISSING_IDEMPOTENCY_KEY&#x60;. Se a operação da chave foi recusada, a repetição responde &#x60;409 WITHDRAW_ALREADY_REFUSED&#x60;, e tentar de novo pede outra chave. | [optional] 

### Return type

[**Withdraw**](Withdraw.md)

### Authorization

[BasicAuth](../README.md#BasicAuth), [BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | Saque registrado. Com a mesma &#x60;Idempotency-Key&#x60; e os mesmos dados, o saque existente, no estado atual. |  * Idempotent-Replayed - &#x60;true&#x60; quando a resposta é a repetição de uma operação que a mesma &#x60;Idempotency-Key&#x60; já tinha criado; o status não muda. Ausente quando a operação nasceu agora. <br>  * Deprecation - Só quando o pedido veio sem &#x60;Idempotency-Key&#x60; (RFC 9745): pedir sem a chave está descontinuado. Valor fixo, &#x60;@1796094000&#x60;. <br>  * Sunset - Só quando o pedido veio sem &#x60;Idempotency-Key&#x60; (RFC 8594): a partir desta data, o pedido sem a chave é &#x60;400&#x60;. Valor fixo, &#x60;Mon, 01 Feb 2027 03:00:00 GMT&#x60;. <br>  |
**400** | Requisição inválida. |  -  |
**401** | Credencial ausente, inválida ou expirada. |  -  |
**403** | Sem permissão: escopo, IP ou operação desabilitada. |  -  |
**409** | Conflito com o estado atual. |  -  |
**412** | Falta um passo antes desta operação. |  -  |
**413** | Corpo da requisição acima de 1 MiB. |  -  |
**422** | Recusa de regra de negócio. |  -  |
**429** | Cota de requisições excedida. |  * Retry-After - Segundos até poder repetir. <br>  |
**500** | Erro interno do servidor. |  -  |
**502** | O banco parceiro não respondeu ou recusou. |  -  |
**503** | Serviço de consulta ou limitador indisponível; nada foi feito. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

