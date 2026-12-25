# payzu_hub.ChargesApi

All URIs are relative to *https://api.hub.payzu.com.br/api/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**get_payment**](ChargesApi.md#get_payment) | **GET** /transactions/payment/{paymentId} | Consultar cobrança
[**get_payment_receipt**](ChargesApi.md#get_payment_receipt) | **GET** /transactions/payment/{paymentId}/receipt | Comprovante da cobrança
[**get_payments**](ChargesApi.md#get_payments) | **GET** /transactions/payment | Listar cobranças
[**post_payment**](ChargesApi.md#post_payment) | **POST** /transactions/payment | Criar cobrança Pix
[**post_payment_cancel**](ChargesApi.md#post_payment_cancel) | **POST** /transactions/payment/{paymentId}/cancel | Cancelar uma cobrança pendente
[**post_payment_refund**](ChargesApi.md#post_payment_refund) | **POST** /transactions/payment/{paymentId}/refund | Estornar cobrança


# **get_payment**
> Payment get_payment(payment_id)

Consultar cobrança

Escopo: `PAYMENT_READ`.

Cobrança com o QR Code, o pagador e os estornos. Aceita o `id` da cobrança e o `paymentId` dos webhooks. Cobrança de outra conta responde o mesmo `404` de uma inexistente.

### Example

* Basic Authentication (BasicAuth):
* Bearer Authentication (BearerAuth):

```python
import payzu_hub
from payzu_hub.models.payment import Payment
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
    api_instance = payzu_hub.ChargesApi(api_client)
    payment_id = 'P20261005113205K7Q2M9XB4TC127431' # str | Identificador da cobrança.

    try:
        # Consultar cobrança
        api_response = api_instance.get_payment(payment_id)
        print("The response of ChargesApi->get_payment:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ChargesApi->get_payment: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **payment_id** | **str**| Identificador da cobrança. | 

### Return type

[**Payment**](Payment.md)

### Authorization

[BasicAuth](../README.md#BasicAuth), [BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Cobrança. |  -  |
**400** | Requisição inválida. |  -  |
**401** | Credencial ausente, inválida ou expirada. |  -  |
**403** | Sem permissão: escopo, IP ou operação desabilitada. |  -  |
**404** | Não encontrado, ou de outra conta. |  -  |
**500** | Erro interno do servidor. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_payment_receipt**
> Receipt get_payment_receipt(payment_id)

Comprovante da cobrança

Escopo: `PAYMENT_READ`.

PDF do comprovante, em base64. Só para cobrança `PAID` ou `REFUNDED`.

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
    api_instance = payzu_hub.ChargesApi(api_client)
    payment_id = 'P20261005113205K7Q2M9XB4TC127431' # str | Identificador da cobrança.

    try:
        # Comprovante da cobrança
        api_response = api_instance.get_payment_receipt(payment_id)
        print("The response of ChargesApi->get_payment_receipt:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ChargesApi->get_payment_receipt: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **payment_id** | **str**| Identificador da cobrança. | 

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

# **get_payments**
> PaymentList get_payments(limit=limit, cursor=cursor, method=method, status=status, date_from=date_from, date_to=date_to, search=search, external_ref=external_ref, end_to_end_id=end_to_end_id, date_field=date_field, sort_direction=sort_direction)

Listar cobranças

Escopo: `PAYMENT_READ`.

Cobranças da conta, da mais recente para a mais antiga, paginadas por cursor. `payerName` e `payerDocument` são o cliente informado na criação.

### Example

* Basic Authentication (BasicAuth):
* Bearer Authentication (BearerAuth):

```python
import payzu_hub
from payzu_hub.models.payment_list import PaymentList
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
    api_instance = payzu_hub.ChargesApi(api_client)
    limit = 56 # int | Itens por página, de 1 a 100. (optional)
    cursor = 'cursor_example' # str | `nextCursor` da página anterior. (optional)
    method = 'method_example' # str | Meio de pagamento. (optional)
    status = 'status_example' # str | Estado da cobrança. (optional)
    date_from = 'date_from_example' # str | Início do período, sobre a data de criação. ISO 8601 ou `AAAA-MM-DD`; data sem hora, ou instante exatamente à meia-noite UTC, vale o dia inteiro no horário de Brasília. (optional)
    date_to = 'date_to_example' # str | Fim do período, sobre a data de criação. ISO 8601 ou `AAAA-MM-DD`; data sem hora, ou instante exatamente à meia-noite UTC, vale o dia inteiro no horário de Brasília. (optional)
    search = 'search_example' # str | Id, nome ou documento do cliente informado na criação. De 3 a 120 caracteres. (optional)
    external_ref = 'pedido-4821' # str | Sua referência, exata. (optional)
    end_to_end_id = 'end_to_end_id_example' # str | Identificador end-to-end do Pix, exato. (optional)
    date_field = 'date_field_example' # str | A data que o período (`dateFrom`/`dateTo`) e a ordem usam: `createdAt` (padrão), a criação da cobrança; ou `paidAt`, o pagamento. Com `paidAt` só vêm cobranças pagas, mesmo sem período: a que nunca foi paga não tem a data. (optional)
    sort_direction = 'sort_direction_example' # str | O sentido da ordem pela data da lista: `desc` (padrão) do mais recente para o mais antigo, `asc` do mais antigo para o mais recente. O desempate é pelo identificador, no mesmo sentido. (optional)

    try:
        # Listar cobranças
        api_response = api_instance.get_payments(limit=limit, cursor=cursor, method=method, status=status, date_from=date_from, date_to=date_to, search=search, external_ref=external_ref, end_to_end_id=end_to_end_id, date_field=date_field, sort_direction=sort_direction)
        print("The response of ChargesApi->get_payments:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ChargesApi->get_payments: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **limit** | **int**| Itens por página, de 1 a 100. | [optional] 
 **cursor** | **str**| &#x60;nextCursor&#x60; da página anterior. | [optional] 
 **method** | **str**| Meio de pagamento. | [optional] 
 **status** | **str**| Estado da cobrança. | [optional] 
 **date_from** | **str**| Início do período, sobre a data de criação. ISO 8601 ou &#x60;AAAA-MM-DD&#x60;; data sem hora, ou instante exatamente à meia-noite UTC, vale o dia inteiro no horário de Brasília. | [optional] 
 **date_to** | **str**| Fim do período, sobre a data de criação. ISO 8601 ou &#x60;AAAA-MM-DD&#x60;; data sem hora, ou instante exatamente à meia-noite UTC, vale o dia inteiro no horário de Brasília. | [optional] 
 **search** | **str**| Id, nome ou documento do cliente informado na criação. De 3 a 120 caracteres. | [optional] 
 **external_ref** | **str**| Sua referência, exata. | [optional] 
 **end_to_end_id** | **str**| Identificador end-to-end do Pix, exato. | [optional] 
 **date_field** | **str**| A data que o período (&#x60;dateFrom&#x60;/&#x60;dateTo&#x60;) e a ordem usam: &#x60;createdAt&#x60; (padrão), a criação da cobrança; ou &#x60;paidAt&#x60;, o pagamento. Com &#x60;paidAt&#x60; só vêm cobranças pagas, mesmo sem período: a que nunca foi paga não tem a data. | [optional] 
 **sort_direction** | **str**| O sentido da ordem pela data da lista: &#x60;desc&#x60; (padrão) do mais recente para o mais antigo, &#x60;asc&#x60; do mais antigo para o mais recente. O desempate é pelo identificador, no mesmo sentido. | [optional] 

### Return type

[**PaymentList**](PaymentList.md)

### Authorization

[BasicAuth](../README.md#BasicAuth), [BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Página de cobranças. |  -  |
**400** | Requisição inválida. |  -  |
**401** | Credencial ausente, inválida ou expirada. |  -  |
**403** | Sem permissão: escopo, IP ou operação desabilitada. |  -  |
**500** | Erro interno do servidor. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **post_payment**
> Payment post_payment(create_payment, idempotency_key=idempotency_key)

Criar cobrança Pix

Escopo: `PAYMENT_WRITE`.

Cria uma cobrança e devolve o Pix copia e cola em `pix.qrCodeText`. A cobrança nasce `PENDING`; o saldo muda quando o pagamento é confirmado, e o aviso é o webhook `PAYMENT_PAID`. Cota: 60 por minuto por credencial e 120 por conta.

### Example

* Basic Authentication (BasicAuth):
* Bearer Authentication (BearerAuth):

```python
import payzu_hub
from payzu_hub.models.create_payment import CreatePayment
from payzu_hub.models.payment import Payment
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
    api_instance = payzu_hub.ChargesApi(api_client)
    create_payment = {"amount":1500,"method":"PIX","description":"Pedido 4821","externalRef":"pedido-4821","customer":{"name":"Maria Souza","document":"52998224725","email":"maria.souza@exemplo.com","phone":"+5511999998888"},"metadata":{"pedido":"4821","canal":"checkout-web"}} # CreatePayment | 
    idempotency_key = '7c1e9a04-5b2d-4f86-a3c1-0d9e8f7a6b5c' # str | Opcional, de 1 a 255 caracteres ASCII visíveis, sem espaço. A mesma chave com o mesmo pedido devolve a cobrança que ela criou, com `200` e `Idempotent-Replayed: true`; com outro pedido, inclusive outro `externalRef`, a resposta é `409 PAYMENT_IDEMPOTENCY_KEY_REUSED`, com os campos diferentes em `details.fields`. `callbackUrl` fica fora da comparação. Convive com o `externalRef`: basta um dos dois. Vale por conta, sem expiração. (optional)

    try:
        # Criar cobrança Pix
        api_response = api_instance.post_payment(create_payment, idempotency_key=idempotency_key)
        print("The response of ChargesApi->post_payment:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ChargesApi->post_payment: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_payment** | [**CreatePayment**](CreatePayment.md)|  | 
 **idempotency_key** | **str**| Opcional, de 1 a 255 caracteres ASCII visíveis, sem espaço. A mesma chave com o mesmo pedido devolve a cobrança que ela criou, com &#x60;200&#x60; e &#x60;Idempotent-Replayed: true&#x60;; com outro pedido, inclusive outro &#x60;externalRef&#x60;, a resposta é &#x60;409 PAYMENT_IDEMPOTENCY_KEY_REUSED&#x60;, com os campos diferentes em &#x60;details.fields&#x60;. &#x60;callbackUrl&#x60; fica fora da comparação. Convive com o &#x60;externalRef&#x60;: basta um dos dois. Vale por conta, sem expiração. | [optional] 

### Return type

[**Payment**](Payment.md)

### Authorization

[BasicAuth](../README.md#BasicAuth), [BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | O &#x60;externalRef&#x60; já tinha uma cobrança com os mesmos dados; ela é devolvida e nada é criado. |  * Idempotent-Replayed - &#x60;true&#x60; quando a resposta é a repetição de uma operação que a mesma &#x60;Idempotency-Key&#x60; já tinha criado; o status não muda. Ausente quando a operação nasceu agora. <br>  |
**201** | Cobrança criada. |  * Idempotent-Replayed - &#x60;true&#x60; quando a resposta é a repetição de uma operação que a mesma &#x60;Idempotency-Key&#x60; já tinha criado; o status não muda. Ausente quando a operação nasceu agora. <br>  |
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

# **post_payment_cancel**
> Payment post_payment_cancel(payment_id)

Cancelar uma cobrança pendente

Cancela uma cobrança Pix ainda pendente, encerrando o QR Code como `EXPIRED` com `canceledAt` preenchido.

### Example

* Basic Authentication (BasicAuth):
* Bearer Authentication (BearerAuth):

```python
import payzu_hub
from payzu_hub.models.payment import Payment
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
    api_instance = payzu_hub.ChargesApi(api_client)
    payment_id = 'P20261005113205K7Q2M9XB4TC127431' # str | Identificador da cobrança.

    try:
        # Cancelar uma cobrança pendente
        api_response = api_instance.post_payment_cancel(payment_id)
        print("The response of ChargesApi->post_payment_cancel:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ChargesApi->post_payment_cancel: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **payment_id** | **str**| Identificador da cobrança. | 

### Return type

[**Payment**](Payment.md)

### Authorization

[BasicAuth](../README.md#BasicAuth), [BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Cobrança cancelada |  -  |
**400** | Requisição inválida. |  -  |
**401** | Credencial ausente, inválida ou expirada. |  -  |
**403** | Sem permissão: escopo, IP ou operação desabilitada. |  -  |
**404** | Não encontrado, ou de outra conta. |  -  |
**412** | Pré-requisito pendente |  -  |
**422** | Cobrança não pode ser cancelada |  -  |
**500** | Erro interno do servidor. |  -  |
**502** | Falha na instituição financeira |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **post_payment_refund**
> PaymentRefunded post_payment_refund(payment_id, idempotency_key=idempotency_key, create_refund=create_refund)

Estornar cobrança

Escopo: `REFUND`.

Devolve ao pagador. Sem corpo ou sem `amount`, devolve o que resta. Corpo que não é JSON válido responde `400` `SCHEMA_MALFORMED_BODY`, e campo diferente de `amount` responde `400` `SCHEMA_INVALID`. A tarifa de estorno é somada por cima. Um estorno de cada vez por cobrança; o desfecho chega pelos webhooks `REFUND_COMPLETED` ou `REFUND_FAILED`. Conta na cota do saque. Com `Idempotency-Key`, repetir o pedido depois de um `502` ou de um tempo esgotado devolve a mesma tentativa, sem uma segunda devolução.

### Example

* Basic Authentication (BasicAuth):
* Bearer Authentication (BearerAuth):

```python
import payzu_hub
from payzu_hub.models.create_refund import CreateRefund
from payzu_hub.models.payment_refunded import PaymentRefunded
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
    api_instance = payzu_hub.ChargesApi(api_client)
    payment_id = 'P20261005113205K7Q2M9XB4TC127431' # str | Identificador da cobrança.
    idempotency_key = '5f0c1d2e-8a7b-4c3d-9e1f-2a3b4c5d6e7f' # str | Valor único por pedido de devolução, de 1 a 255 caracteres ASCII visíveis, sem espaço. Repetir a chave com o mesmo pedido (a mesma cobrança e o mesmo `amount`, ou de novo sem `amount`) devolve a tentativa original no estado em que está, sem novo envio ao banco; com outro pedido, `409`. Vale por conta, sem expiração. Sem a chave, o pedido ainda é aceito, e a resposta traz `Deprecation` e `Sunset`; a partir de 1º de fevereiro de 2027, sem ela a resposta é `400 REFUND_MISSING_IDEMPOTENCY_KEY`. Se a operação da chave foi recusada, a repetição responde `409 REFUND_ALREADY_REFUSED`, e tentar de novo pede outra chave. (optional)
    create_refund = {"amount":1000} # CreateRefund |  (optional)

    try:
        # Estornar cobrança
        api_response = api_instance.post_payment_refund(payment_id, idempotency_key=idempotency_key, create_refund=create_refund)
        print("The response of ChargesApi->post_payment_refund:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ChargesApi->post_payment_refund: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **payment_id** | **str**| Identificador da cobrança. | 
 **idempotency_key** | **str**| Valor único por pedido de devolução, de 1 a 255 caracteres ASCII visíveis, sem espaço. Repetir a chave com o mesmo pedido (a mesma cobrança e o mesmo &#x60;amount&#x60;, ou de novo sem &#x60;amount&#x60;) devolve a tentativa original no estado em que está, sem novo envio ao banco; com outro pedido, &#x60;409&#x60;. Vale por conta, sem expiração. Sem a chave, o pedido ainda é aceito, e a resposta traz &#x60;Deprecation&#x60; e &#x60;Sunset&#x60;; a partir de 1º de fevereiro de 2027, sem ela a resposta é &#x60;400 REFUND_MISSING_IDEMPOTENCY_KEY&#x60;. Se a operação da chave foi recusada, a repetição responde &#x60;409 REFUND_ALREADY_REFUSED&#x60;, e tentar de novo pede outra chave. | [optional] 
 **create_refund** | [**CreateRefund**](CreateRefund.md)|  | [optional] 

### Return type

[**PaymentRefunded**](PaymentRefunded.md)

### Authorization

[BasicAuth](../README.md#BasicAuth), [BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | A cobrança relida, com a tentativa deste pedido em &#x60;refund&#x60; e em &#x60;refunds&#x60;. |  * Idempotent-Replayed - &#x60;true&#x60; quando a resposta é a repetição de uma operação que a mesma &#x60;Idempotency-Key&#x60; já tinha criado; o status não muda. Ausente quando a operação nasceu agora. <br>  * Deprecation - Só quando o pedido veio sem &#x60;Idempotency-Key&#x60; (RFC 9745): pedir sem a chave está descontinuado. Valor fixo, &#x60;@1796094000&#x60;. <br>  * Sunset - Só quando o pedido veio sem &#x60;Idempotency-Key&#x60; (RFC 8594): a partir desta data, o pedido sem a chave é &#x60;400&#x60;. Valor fixo, &#x60;Mon, 01 Feb 2027 03:00:00 GMT&#x60;. <br>  |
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

