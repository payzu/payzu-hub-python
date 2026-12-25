# payzu_hub.AccountApi

All URIs are relative to *https://api.hub.payzu.com.br/api/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**get_account**](AccountApi.md#get_account) | **GET** /transactions/account | Consultar a conta
[**get_balance**](AccountApi.md#get_balance) | **GET** /transactions/balance | Consultar saldo
[**get_limits**](AccountApi.md#get_limits) | **GET** /transactions/limits | Consultar limites e tarifas
[**get_metrics**](AccountApi.md#get_metrics) | **GET** /transactions/metrics | Consultar métricas
[**get_statement**](AccountApi.md#get_statement) | **GET** /transactions/statement | Consultar extrato


# **get_account**
> MerchantAccount get_account()

Consultar a conta

Retorna os dados da conta vinculada à credencial: identificador, situação operacional, operações bloqueadas, titular e dados bancários.

### Example

* Basic Authentication (BasicAuth):
* Bearer Authentication (BearerAuth):

```python
import payzu_hub
from payzu_hub.models.merchant_account import MerchantAccount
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
    api_instance = payzu_hub.AccountApi(api_client)

    try:
        # Consultar a conta
        api_response = api_instance.get_account()
        print("The response of AccountApi->get_account:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AccountApi->get_account: %s\n" % e)
```



### Parameters

This endpoint does not need any parameter.

### Return type

[**MerchantAccount**](MerchantAccount.md)

### Authorization

[BasicAuth](../README.md#BasicAuth), [BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Dados da conta |  -  |
**401** | Credencial ausente, inválida ou expirada. |  -  |
**403** | Sem permissão: escopo, IP ou operação desabilitada. |  -  |
**500** | Erro interno do servidor. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_balance**
> Balance get_balance()

Consultar saldo

Escopo: `STATEMENT_READ`.

Saldo disponível e bloqueado. `available` é o total das linhas do extrato.

### Example

* Basic Authentication (BasicAuth):
* Bearer Authentication (BearerAuth):

```python
import payzu_hub
from payzu_hub.models.balance import Balance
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
    api_instance = payzu_hub.AccountApi(api_client)

    try:
        # Consultar saldo
        api_response = api_instance.get_balance()
        print("The response of AccountApi->get_balance:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AccountApi->get_balance: %s\n" % e)
```



### Parameters

This endpoint does not need any parameter.

### Return type

[**Balance**](Balance.md)

### Authorization

[BasicAuth](../README.md#BasicAuth), [BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Saldo. |  -  |
**401** | Credencial ausente, inválida ou expirada. |  -  |
**403** | Sem permissão: escopo, IP ou operação desabilitada. |  -  |
**412** | Falta um passo antes desta operação. |  -  |
**500** | Erro interno do servidor. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_limits**
> AccountLimits get_limits()

Consultar limites e tarifas

Escopo: `STATEMENT_READ`.

Limites, tarifas e tetos diários vigentes para a conta, já resolvidos. Valores em centavos e percentuais em basis points.

### Example

* Basic Authentication (BasicAuth):
* Bearer Authentication (BearerAuth):

```python
import payzu_hub
from payzu_hub.models.account_limits import AccountLimits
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
    api_instance = payzu_hub.AccountApi(api_client)

    try:
        # Consultar limites e tarifas
        api_response = api_instance.get_limits()
        print("The response of AccountApi->get_limits:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AccountApi->get_limits: %s\n" % e)
```



### Parameters

This endpoint does not need any parameter.

### Return type

[**AccountLimits**](AccountLimits.md)

### Authorization

[BasicAuth](../README.md#BasicAuth), [BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Limites e tarifas. |  -  |
**401** | Credencial ausente, inválida ou expirada. |  -  |
**403** | Sem permissão: escopo, IP ou operação desabilitada. |  -  |
**500** | Erro interno do servidor. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_metrics**
> AccountMetrics get_metrics(date_from=date_from, date_to=date_to)

Consultar métricas

Escopo: `STATEMENT_READ`.

Números do período: cobranças, conversão, estornos, contestações, saques, depósitos e tarifas. Calculado a cada chamada, sem cache.

### Example

* Basic Authentication (BasicAuth):
* Bearer Authentication (BearerAuth):

```python
import payzu_hub
from payzu_hub.models.account_metrics import AccountMetrics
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
    api_instance = payzu_hub.AccountApi(api_client)
    date_from = '2026-09-01' # str | Início do período. Sem `dateFrom` e `dateTo`, vale os últimos 30 dias. (optional)
    date_to = '2026-09-30' # str | Fim do período. ISO 8601 ou `AAAA-MM-DD`. (optional)

    try:
        # Consultar métricas
        api_response = api_instance.get_metrics(date_from=date_from, date_to=date_to)
        print("The response of AccountApi->get_metrics:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AccountApi->get_metrics: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **date_from** | **str**| Início do período. Sem &#x60;dateFrom&#x60; e &#x60;dateTo&#x60;, vale os últimos 30 dias. | [optional] 
 **date_to** | **str**| Fim do período. ISO 8601 ou &#x60;AAAA-MM-DD&#x60;. | [optional] 

### Return type

[**AccountMetrics**](AccountMetrics.md)

### Authorization

[BasicAuth](../README.md#BasicAuth), [BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Métricas do período. |  -  |
**400** | Requisição inválida. |  -  |
**401** | Credencial ausente, inválida ou expirada. |  -  |
**403** | Sem permissão: escopo, IP ou operação desabilitada. |  -  |
**500** | Erro interno do servidor. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_statement**
> Statement get_statement(limit=limit, cursor=cursor, date_from=date_from, date_to=date_to, amount=amount, end_to_end_id=end_to_end_id, document=document, name=name, status=status, sort_by=sort_by, sort_direction=sort_direction)

Consultar extrato

Escopo: `STATEMENT_READ`.

Lançamentos que mexeram no saldo disponível, paginados por cursor. Cada linha é um lançamento, não uma operação: a cobrança paga entra já sem a tarifa e o saque entra como reserva de `amount + serviceFee`. Os filtros valem juntos, e parâmetro desconhecido responde `400`.

### Example

* Basic Authentication (BasicAuth):
* Bearer Authentication (BearerAuth):

```python
import payzu_hub
from payzu_hub.models.statement import Statement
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
    api_instance = payzu_hub.AccountApi(api_client)
    limit = 56 # int | Itens por página, de 1 a 100. (optional)
    cursor = 'cursor_example' # str | `nextCursor` da página anterior. (optional)
    date_from = 'date_from_example' # str | Início do período, sobre a data de criação. ISO 8601 ou `AAAA-MM-DD`; data sem hora, ou instante exatamente à meia-noite UTC, vale o dia inteiro no horário de Brasília. (optional)
    date_to = 'date_to_example' # str | Fim do período, sobre a data de criação. ISO 8601 ou `AAAA-MM-DD`; data sem hora, ou instante exatamente à meia-noite UTC, vale o dia inteiro no horário de Brasília. (optional)
    amount = 56 # int | Valor em centavos, sem sinal. Casa a entrada e a saída desse valor, e também o valor bruto da operação. (optional)
    end_to_end_id = 'end_to_end_id_example' # str | End-to-end do Pix. (optional)
    document = 'document_example' # str | Documento de quem pagou; pontuação é ignorada. Nas saídas, busca na chave de destino. (optional)
    name = 'name_example' # str | A partir de 2 caracteres, sem diferenciar maiúsculas. Nome de quem pagou nas entradas, chave nas saídas. (optional)
    status = 'status_example' # str | `PROCESSING`, `SETTLED` e `RETURNED` filtram pelo `status` da linha e trazem só as linhas com esse valor: em andamento, concluída, ou recusada ou cancelada, com o valor de volta ao saldo. Só linhas de saque, de pagamento de QR Code, de estorno e de transferência têm `status`. Com eles, a página pode vir com menos itens que o `limit`, ou vazia, e ainda trazer `nextCursor`. Os outros cinco filtram pelo estado da operação de origem, não pelo `status` da linha, e trazem todas as linhas dela. `PENDING`: cobrança aguardando pagamento ou saque sem desfecho. `COMPLETED`: cobrança paga, saque pago ou Pix recebido. `CANCELED`: cobrança vencida ou saque recusado. `REFUNDED`: cobrança com estorno concluído. `WAITING_FOR_REFUND`: cobrança com estorno em andamento. Com estes cinco, linhas de transferência e de contestação ficam de fora. (optional)
    sort_by = 'sort_by_example' # str | Campo de ordenação. (optional)
    sort_direction = 'sort_direction_example' # str | Direção da ordenação. (optional)

    try:
        # Consultar extrato
        api_response = api_instance.get_statement(limit=limit, cursor=cursor, date_from=date_from, date_to=date_to, amount=amount, end_to_end_id=end_to_end_id, document=document, name=name, status=status, sort_by=sort_by, sort_direction=sort_direction)
        print("The response of AccountApi->get_statement:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AccountApi->get_statement: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **limit** | **int**| Itens por página, de 1 a 100. | [optional] 
 **cursor** | **str**| &#x60;nextCursor&#x60; da página anterior. | [optional] 
 **date_from** | **str**| Início do período, sobre a data de criação. ISO 8601 ou &#x60;AAAA-MM-DD&#x60;; data sem hora, ou instante exatamente à meia-noite UTC, vale o dia inteiro no horário de Brasília. | [optional] 
 **date_to** | **str**| Fim do período, sobre a data de criação. ISO 8601 ou &#x60;AAAA-MM-DD&#x60;; data sem hora, ou instante exatamente à meia-noite UTC, vale o dia inteiro no horário de Brasília. | [optional] 
 **amount** | **int**| Valor em centavos, sem sinal. Casa a entrada e a saída desse valor, e também o valor bruto da operação. | [optional] 
 **end_to_end_id** | **str**| End-to-end do Pix. | [optional] 
 **document** | **str**| Documento de quem pagou; pontuação é ignorada. Nas saídas, busca na chave de destino. | [optional] 
 **name** | **str**| A partir de 2 caracteres, sem diferenciar maiúsculas. Nome de quem pagou nas entradas, chave nas saídas. | [optional] 
 **status** | **str**| &#x60;PROCESSING&#x60;, &#x60;SETTLED&#x60; e &#x60;RETURNED&#x60; filtram pelo &#x60;status&#x60; da linha e trazem só as linhas com esse valor: em andamento, concluída, ou recusada ou cancelada, com o valor de volta ao saldo. Só linhas de saque, de pagamento de QR Code, de estorno e de transferência têm &#x60;status&#x60;. Com eles, a página pode vir com menos itens que o &#x60;limit&#x60;, ou vazia, e ainda trazer &#x60;nextCursor&#x60;. Os outros cinco filtram pelo estado da operação de origem, não pelo &#x60;status&#x60; da linha, e trazem todas as linhas dela. &#x60;PENDING&#x60;: cobrança aguardando pagamento ou saque sem desfecho. &#x60;COMPLETED&#x60;: cobrança paga, saque pago ou Pix recebido. &#x60;CANCELED&#x60;: cobrança vencida ou saque recusado. &#x60;REFUNDED&#x60;: cobrança com estorno concluído. &#x60;WAITING_FOR_REFUND&#x60;: cobrança com estorno em andamento. Com estes cinco, linhas de transferência e de contestação ficam de fora. | [optional] 
 **sort_by** | **str**| Campo de ordenação. | [optional] 
 **sort_direction** | **str**| Direção da ordenação. | [optional] 

### Return type

[**Statement**](Statement.md)

### Authorization

[BasicAuth](../README.md#BasicAuth), [BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Página do extrato. |  -  |
**400** | Requisição inválida. |  -  |
**401** | Credencial ausente, inválida ou expirada. |  -  |
**403** | Sem permissão: escopo, IP ou operação desabilitada. |  -  |
**500** | Erro interno do servidor. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

