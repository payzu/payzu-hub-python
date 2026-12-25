# PayZu Conta Hub para Python

SDK oficial da API PayZu Conta Hub: cobranças e saques Pix, chaves, transferências, extrato, infrações e webhooks.

IA: leia o [AGENTS.md](https://github.com/payzu/payzu-hub-python/blob/main/AGENTS.md).

## Instalação

```bash
pip install payzu-hub
```

Python 3.10 ou superior.

## Primeira chamada

```python
import os

import payzu_hub

configuration = payzu_hub.Configuration(
    host="https://api.hub.payzu.com.br/api/v1",
    access_token=os.environ["PAYZU_TOKEN"],
)

with payzu_hub.ApiClient(configuration) as client:
    payment = payzu_hub.ChargesApi(client).post_payment(
        idempotency_key="pedido-1234",
        create_payment=payzu_hub.CreatePayment(
            amount=1500,
            method="PIX",
            externalRef="pedido-1234",
            customer=payzu_hub.CreatePaymentCustomer(name="Maria Silva", document="52998224725"),
        ),
    )
    print(payment.id, payment.pix.qr_code_text)
```

Valores são inteiros em centavos: `9990` é R$ 99,90.

## Ambientes

| Ambiente | Endereço |
|---|---|
| Produção | `https://api.hub.payzu.com.br/api/v1` |

Não há ambiente de teste: toda chamada age na conta de verdade.

## Erros

```python
import json

try:
    ...  # chamada
except payzu_hub.ApiException as error:
    print(error.status, json.loads(error.body)["code"])
```

Decida pelo código, que não muda, e não pela mensagem.

## Classes

`AuthenticationApi`, `ChargesApi`, `WithdrawalsApi`, `PixApi`, `PixKeysApi`, `InternalTransfersApi`, `DepositsApi`, `AccountApi`, `InfractionsApi`, `WebhooksApi`, `StatusApi`.

As operações e os campos de cada uma estão em [docs](https://github.com/payzu/payzu-hub-python/tree/main/docs).

## Documentação

[docs.payzu.com.br](https://docs.payzu.com.br)

## Licença

MIT
