# payzu_hub.InfractionsApi

All URIs are relative to *https://api.hub.payzu.com.br/api/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**get_infraction**](InfractionsApi.md#get_infraction) | **GET** /transactions/infractions/{protocol} | Consultar contestação MED
[**get_infractions**](InfractionsApi.md#get_infractions) | **GET** /transactions/infractions | Listar contestações MED


# **get_infraction**
> Infraction get_infraction(protocol)

Consultar contestação MED

Escopo: `INFRACTION_READ`.

Contestação pelo protocolo, que vem no webhook `INFRACTION_OPENED`.

### Example

* Basic Authentication (BasicAuth):
* Bearer Authentication (BearerAuth):

```python
import payzu_hub
from payzu_hub.models.infraction import Infraction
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
    api_instance = payzu_hub.InfractionsApi(api_client)
    protocol = 'b1c2d3e4-5f60-4a7b-8c9d-0e1f2a3b4c5d' # str | Protocolo da contestação.

    try:
        # Consultar contestação MED
        api_response = api_instance.get_infraction(protocol)
        print("The response of InfractionsApi->get_infraction:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling InfractionsApi->get_infraction: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **protocol** | **str**| Protocolo da contestação. | 

### Return type

[**Infraction**](Infraction.md)

### Authorization

[BasicAuth](../README.md#BasicAuth), [BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Contestação. |  -  |
**400** | Requisição inválida. |  -  |
**401** | Credencial ausente, inválida ou expirada. |  -  |
**403** | Sem permissão: escopo, IP ou operação desabilitada. |  -  |
**404** | Não encontrado, ou de outra conta. |  -  |
**500** | Erro interno do servidor. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_infractions**
> InfractionList get_infractions(limit=limit, cursor=cursor, date_from=date_from, date_to=date_to, status=status, open=open, type=type, analysis_result=analysis_result, sort_direction=sort_direction)

Listar contestações MED

Escopo: `INFRACTION_READ`.

Contestações abertas contra a conta, da mais recente para a mais antiga pela data de abertura, paginadas por cursor. A resposta a uma contestação é feita no painel.

### Example

* Basic Authentication (BasicAuth):
* Bearer Authentication (BearerAuth):

```python
import payzu_hub
from payzu_hub.models.infraction_list import InfractionList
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
    api_instance = payzu_hub.InfractionsApi(api_client)
    limit = 56 # int | Itens por página, de 1 a 100. (optional)
    cursor = 'cursor_example' # str | `nextCursor` da página anterior. (optional)
    date_from = 'date_from_example' # str | Início do período, sobre a data de abertura. ISO 8601 ou `AAAA-MM-DD`; data sem hora, ou instante exatamente à meia-noite UTC, vale o dia inteiro no horário de Brasília. (optional)
    date_to = 'date_to_example' # str | Fim do período, sobre a data de abertura. ISO 8601 ou `AAAA-MM-DD`; data sem hora, ou instante exatamente à meia-noite UTC, vale o dia inteiro no horário de Brasília. (optional)
    status = 'status_example' # str | Um estado exato. Com `status`, o `open` é ignorado. (optional)
    open = True # bool | `true` traz só as que ainda correm: todo estado que não é `CLOSED` nem `CANCELLED`. (optional)
    type = 'type_example' # str | Motivo alegado. (optional)
    analysis_result = 'analysis_result_example' # str | Desfecho. (optional)
    sort_direction = 'sort_direction_example' # str | O sentido da ordem pela data da lista: `desc` (padrão) do mais recente para o mais antigo, `asc` do mais antigo para o mais recente. O desempate é pelo identificador, no mesmo sentido. (optional)

    try:
        # Listar contestações MED
        api_response = api_instance.get_infractions(limit=limit, cursor=cursor, date_from=date_from, date_to=date_to, status=status, open=open, type=type, analysis_result=analysis_result, sort_direction=sort_direction)
        print("The response of InfractionsApi->get_infractions:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling InfractionsApi->get_infractions: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **limit** | **int**| Itens por página, de 1 a 100. | [optional] 
 **cursor** | **str**| &#x60;nextCursor&#x60; da página anterior. | [optional] 
 **date_from** | **str**| Início do período, sobre a data de abertura. ISO 8601 ou &#x60;AAAA-MM-DD&#x60;; data sem hora, ou instante exatamente à meia-noite UTC, vale o dia inteiro no horário de Brasília. | [optional] 
 **date_to** | **str**| Fim do período, sobre a data de abertura. ISO 8601 ou &#x60;AAAA-MM-DD&#x60;; data sem hora, ou instante exatamente à meia-noite UTC, vale o dia inteiro no horário de Brasília. | [optional] 
 **status** | **str**| Um estado exato. Com &#x60;status&#x60;, o &#x60;open&#x60; é ignorado. | [optional] 
 **open** | **bool**| &#x60;true&#x60; traz só as que ainda correm: todo estado que não é &#x60;CLOSED&#x60; nem &#x60;CANCELLED&#x60;. | [optional] 
 **type** | **str**| Motivo alegado. | [optional] 
 **analysis_result** | **str**| Desfecho. | [optional] 
 **sort_direction** | **str**| O sentido da ordem pela data da lista: &#x60;desc&#x60; (padrão) do mais recente para o mais antigo, &#x60;asc&#x60; do mais antigo para o mais recente. O desempate é pelo identificador, no mesmo sentido. | [optional] 

### Return type

[**InfractionList**](InfractionList.md)

### Authorization

[BasicAuth](../README.md#BasicAuth), [BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Página de contestações. |  -  |
**400** | Requisição inválida. |  -  |
**401** | Credencial ausente, inválida ou expirada. |  -  |
**403** | Sem permissão: escopo, IP ou operação desabilitada. |  -  |
**500** | Erro interno do servidor. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

